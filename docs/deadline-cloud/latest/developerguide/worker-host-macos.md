

# Set up a macOS worker host

You can run Deadline Cloud workers on macOS hosts in a customer-managed fleet. A macOS worker host runs the same worker agent as Linux and Windows hosts, and it obtains work from the same queues. Two parts of the setup work differently from Linux, and both cause every job on the host to fail if you skip them. Read [How macOS hosts differ from Linux hosts](#worker-host-macos-differences) before you begin.

**Note**  
macOS support in the worker agent installer was introduced in worker agent version 0.31.1. The virtual file system (VFS) for job attachments is not supported on macOS. If you pass the `--vfs-install-path` option to the installer on a macOS host, the installation stops with an error. Worker agent 0.33.7 and later require Python 3.10 or later.

## How macOS hosts differ from Linux hosts
<a name="worker-host-macos-differences"></a>

**Every `jobRunAsUser` must be a member of the job group.** On Linux, the session root directory is `/sessions` at the top level of the file system, so a job user can reach its own session directory whatever groups it belongs to. macOS seals the root volume as read only, so the worker agent nests the session root at `/var/lib/deadline/sessions`. The parent directory, `/var/lib/deadline`, is mode 0750 and is group owned by the job group, so reaching a session directory requires membership in that group. A `jobRunAsUser` outside the job group receives a permission denied error on its own session path and every job assigned to it fails. The nested path is more restrictive than the Linux layout: a job user outside the group can't reach the session directories of other queues.

**You must grant the agent user permission to run commands as the job users.** The worker agent runs each job as the queue's `jobRunAsUser` through `sudo`. The installer doesn't create the `sudoers` rule that allows it, on macOS or on Linux. Without the rule, jobs fail to start. The `--allow-shutdown` option doesn't cover the rule either: that option creates only the `sudoers` rule that lets the agent shut down the host.

## Prerequisites
<a name="worker-host-macos-prerequisites"></a>

Before you set up a macOS worker host, make sure that you have the following:
+ A customer-managed fleet with the operating system family set to `MACOS` and the CPU architecture set to `arm64`. For more information, see [Create a customer-managed fleet](create-a-cmf.md).
+ A queue associated with the fleet that has `jobRunAsUser` set to `QUEUE_CONFIGURED_USER`, with a POSIX user and group. The agent user must be a member of the group that the queue configures, because the agent sets the group ownership of that queue's credentials directory to it. Pass that group to the installer's `--group` option in the following procedure, which adds the agent user to it. If a queue configures a different group, add the agent user to that group as well.
+ A Mac with `arm64` (Apple silicon) hardware.
+ Python 3.10 or later and `sudo` privileges on the host. The `/usr/bin/python3` that ships with the Xcode Command Line Tools is Python 3.9, which installs only worker agent 0.33.6 and earlier, so install a newer Python, for example from the [Python downloads for macOS](https://www.python.org/downloads/macos/) on the Python website. Install it in a location that every user on the host can read, such as `/Library/Frameworks`. The agent runs a small helper as each job user with the same interpreter, so a Python in one user's home directory causes jobs to fail.

## Set up the host
<a name="worker-host-macos-setup"></a>

In the first procedure, steps 3 and 4 depend on each other. You write the `sudoers` rule in step 3, and it names the agent user that the installer creates in step 4, so you can't test the rule until step 4 has run. Work through the steps in order and verify the rule where step 4 says to.

**To install and configure the worker agent**

1. Install the worker agent program files into a Python virtual environment. Replace {{PYTHON}} with the path to the Python 3.10 or later interpreter from the prerequisites, for example `/Library/Frameworks/Python.framework/Versions/3.12/bin/python3`.

   ```bash
   sudo {{PYTHON}} -m venv /opt/deadline/worker
   sudo /opt/deadline/worker/bin/pip install deadline-cloud-worker-agent
   ```

1. Create the job group and the job users. The installer creates the job group if it doesn't exist, and it never creates the job users, so create each `jobRunAsUser` yourself. Replace {{JOB\_USER}} with the POSIX user name configured on the queue, and {{PASSWORD}} with a randomly generated password.

   ```bash
   sudo dseditgroup -o create deadline-job-users
   sudo sysadminctl -addUser {{JOB_USER}} -fullName "Deadline Job User" \
       -password '{{PASSWORD}}' -shell /bin/zsh
   sudo createhomedir -c -u {{JOB_USER}}
   ```

   Add the job user to the job group. Jobs fail without this membership. For more information, see [How macOS hosts differ from Linux hosts](#worker-host-macos-differences).

   ```bash
   sudo dseditgroup -o edit -a {{JOB_USER}} -t user deadline-job-users
   ```

   Each job user needs a home directory and a valid login shell, because the worker agent starts a login shell when it runs a job as that user. A missing home directory or a home directory owned by another account causes jobs to fail. To keep a job user out of the login window, mark the account as hidden.

   ```bash
   sudo dscl . -create /Users/{{JOB_USER}} IsHidden 1
   ```

1. Allow the agent user to run commands as each job user. Write the `sudoers` rule to a temporary file, validate it with `visudo`, and then move it into place. A malformed file in `/etc/sudoers.d` breaks `sudo` for every user on the host.

   ```bash
   TMP=$(mktemp)
   echo "deadline-worker ALL=({{JOB_USER}}) NOPASSWD: ALL" > "$TMP"
   sudo visudo -cf "$TMP" && sudo chown root:wheel "$TMP" && sudo chmod 440 "$TMP" \
       && sudo mv "$TMP" /etc/sudoers.d/deadline-job-user-impersonation
   ```

   The rule names the agent user, which the installer creates in the next step. You can write the rule first, but you can't test it until that account exists.

1. Run the installer. Replace {{FARM\_ID}}, {{FLEET\_ID}}, and {{REGION}} with the values for your fleet.

   ```bash
   sudo /opt/deadline/worker/bin/install-deadline-worker \
       --farm-id {{FARM_ID}} \
       --fleet-id {{FLEET_ID}} \
       --region {{REGION}} \
       --user deadline-worker \
       --group deadline-job-users \
       -y
   ```

   The installer creates the agent user, the persistence and session directories, the configuration file at `/etc/amazon/deadline/worker.toml`, and the `launchd` daemon at `/Library/LaunchDaemons/com.amazon.deadline.worker-agent.plist`.

   The installer installs the daemon but doesn't start it. Start it after you configure credentials, as the next procedure describes. The installer's `--start` option starts the agent immediately, before credentials are in place.

   Omit the `--allow-shutdown` option. With that option, the agent shuts the host down when the service stops the worker, so the Mac stays powered off until someone turns it back on. Omitting the option sets `shutdown_on_stop = false` in `worker.toml`.

   Now that the agent user exists, confirm that the `sudoers` rule from the previous step works. The following command prints the job user name.

   ```bash
   sudo -u deadline-worker sudo -n -u {{JOB_USER}} -i /usr/bin/id -un
   ```

The host is configured at this point, but the agent is not running yet. Give it credentials, load the daemon, and confirm that the worker joins the fleet.

**To give the agent credentials and start it**

1. Give the agent AWS credentials. The agent reads them from the `.aws` directory in the agent user's home directory, which the installer sets to `/var/lib/deadline-worker` by default. Create the directory, and then configure credentials in it as [Configuring AWS credentials](aws-credentials.md) describes for on-premises workers.

   ```bash
   sudo install -d -o deadline-worker -m 700 /var/lib/deadline-worker/.aws
   ```

   Make sure that every file you create in the directory is owned by the agent user and readable by that user only.

1. Start the daemon and check that it is running.

   ```bash
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.amazon.deadline.worker-agent.plist
   sudo launchctl print system/com.amazon.deadline.worker-agent | grep -E "state|pid"
   ```

   Look for a `pid` value in the output. The `launchctl kickstart` command reports a process ID even when the process exits immediately, so its output alone doesn't confirm that the agent is running.

1. Follow the agent log.

   ```bash
   sudo tail -f /var/log/amazon/deadline/worker-agent.log
   ```

   The daemon sends its standard output and standard error to `/dev/null` by design. The agent writes its own log to `/var/log/amazon/deadline/worker-agent.log`.

1. Confirm that the worker reaches the `IDLE` state in the Deadline Cloud monitor, and then submit a job to a queue that uses a queue-configured user. A job whose command runs `id -un` and fails when the name doesn't match the expected job user verifies the group membership and the `sudoers` rule in one step. For more information about testing a fleet, see [Test the configuration of your worker host](test-software.md).

## Troubleshoot a macOS worker host
<a name="worker-host-macos-troubleshooting"></a>


| Symptom | Cause | Resolution | 
| --- | --- | --- | 
| A job fails with a permission denied error on its session path. | The queue's `jobRunAsUser` isn't a member of the job group. | Add the job user to the job group with `dseditgroup -o edit -a`, then retry the job. For more information, see [How macOS hosts differ from Linux hosts](#worker-host-macos-differences). | 
| A job fails to start as the queue's `jobRunAsUser`. | The `sudoers` rule is missing, or the job user has no home directory or no valid login shell. | Verify the rule with `sudo -u deadline-worker sudo -n -u {{JOB_USER}} -i /usr/bin/id -un`. If the command fails, add the rule. If it succeeds, check the job user's home directory ownership and login shell. | 
| The agent fails with a permission error when it sets the group ownership of a queue's credentials directory, and no session starts. | The agent user isn't a member of the group that the queue configures. The agent doesn't run as `root`, so it can only set a group that it belongs to. | Add the agent user to the queue's configured group with `dseditgroup -o edit -a`, then restart the daemon. | 
| The daemon reports no `pid`, and the log has no entries from today. | `launchd` can't change into the daemon's working directory. Reinstalling under a different `--user` leaves the new agent user with a home directory that the previous user owns. | Remove the previous agent user and its home directory, then run the installer again. | 
| The agent logs a `ConflictException` with the message `reached its maxWorkerCount` when it creates a worker. | Worker records in a terminal state still count against the fleet's worker capacity. | Delete the terminal worker records with the `DeleteWorker` operation, or raise the fleet's `maxWorkerCount`. | 
| The agent logs `Unable to determine signal target: unable to detect subprocess before timeout`. | The agent allows one second to discover the process to signal, and Python startup can take longer on a loaded host. | No action is needed. The agent retries the discovery when it needs to send a signal, so canceling a job and stopping its process group still work. | 
| The agent logs `Could not directly send signal {signal_name} to {process.pid}` with the braces unresolved. | The log message doesn't substitute its values. | No action is needed. The message doesn't indicate a problem with the job or the worker. | 