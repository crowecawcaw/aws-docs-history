

# Send a notification when a CloudWatch alarm fires using an AWS SDK

The following code example shows how to create an Amazon SNS topic, subscribe an email endpoint, create a CloudWatch alarm that publishes to the topic, send a test message, and verify the alarm configuration.

------
#### [ Python ]

**SDK for Python (Boto3)**  
 There's more on GitHub. Find the complete example and learn how to set up and run in the [AWS Code Examples Repository](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/python/example_code/sns#code-examples). 
Run the scenario.  

```python
class AlarmVerificationError(Exception):
    """Raised when the alarm is not configured to notify the scenario's topic."""


class CloudWatchAlarmNotificationScenario:
    """Runs the Amazon SNS CloudWatch alarm notification scenario."""

    def __init__(
        self,
        sns_wrapper: SnsWrapper,
        cw_wrapper: CloudWatchWrapper,
        confirmation_timeout: float = 300,
        poll_interval: float = 5,
        sleep: Callable[[float], None] = time.sleep,
    ) -> None:
        """
        Initialize the scenario.

        :param sns_wrapper: An SnsWrapper instance for SNS operations.
        :param cw_wrapper: A CloudWatchWrapper instance for CloudWatch operations.
        :param confirmation_timeout: The seconds to wait for the email
                                     subscription to be confirmed.
        :param poll_interval: The seconds between confirmation checks.
        :param sleep: The function used to wait between checks.
        """
        self.sns_wrapper = sns_wrapper
        self.cw_wrapper = cw_wrapper
        self.confirmation_timeout = confirmation_timeout
        self.poll_interval = poll_interval
        self._sleep = sleep
        self.topic_arn = None
        self.subscription_arn = None
        self.alarm_name = None

    @staticmethod
    def _new_run_suffix() -> str:
        """Return a random suffix that makes this run's resource names unique."""
        return uuid.uuid4().hex[:12]

    def run(self, email: str) -> None:
        """
        Run the full scenario, including cleanup.

        :param email: The email address to subscribe to the SNS topic.
        """
        # A random suffix keeps two runs that start at the same time from
        # sharing a topic or alarm. CreateTopic returns the existing topic when
        # the name is already in use, so a shared name would let one run's
        # cleanup delete the other run's resources.
        suffix = self._new_run_suffix()
        topic_name = f"alarm-notification-topic-{suffix}"
        alarm_name = f"high-cpu-alarm-{suffix}"
        # Cleanup only deletes resources this run started to create, so these
        # stay None until the matching step runs.
        self.topic_arn = None
        self.subscription_arn = None
        self.alarm_name = None

        print("-" * 68)
        print("Welcome to the Amazon SNS CloudWatch Alarm Notification Scenario!")
        print("-" * 68)

        try:
            # Step 1 — Create an SNS topic
            self._step_create_topic(topic_name)

            # Step 2 — Subscribe an email endpoint
            self._step_subscribe(email)

            # Step 3 — Set topic display name
            self._step_set_display_name()

            # Step 4 — Create a CloudWatch metric alarm
            self._step_create_alarm(alarm_name)

            # Step 5 — Wait for the email subscription to be confirmed
            confirmed = self._step_wait_for_confirmation()

            # Step 6 — Publish a test notification
            if confirmed:
                self._step_publish_test()
            else:
                print("\nStep 6 — Publish a test notification")
                print(
                    "  Skipped, because the subscription is not confirmed and "
                    "SNS does not deliver to unconfirmed email subscriptions."
                )

            # Step 7 — Describe the alarm and verify it
            self._step_describe_alarm()

        finally:
            # Cleanup — always runs, even if an error occurs
            self._cleanup()

    def _step_create_topic(self, topic_name: str) -> None:
        """Step 1: Create an SNS topic."""
        print("\nStep 1 — Create an SNS topic")
        print(f"  Creating SNS topic: {topic_name}")
        self.topic_arn = self.sns_wrapper.create_topic(topic_name)
        print(f"  Created SNS topic: {topic_name}")
        print(f"  Topic ARN: {self.topic_arn}")

    def _step_subscribe(self, email: str) -> None:
        """Step 2: Subscribe an email endpoint to the topic."""
        print("\nStep 2 — Subscribe an email endpoint to the topic")
        print(f"  Subscribing endpoint: {email}")
        self.subscription_arn = self.sns_wrapper.subscribe(
            topic_arn=self.topic_arn,
            protocol="email",
            endpoint=email,
        )
        print("  Subscribed email endpoint to topic.")
        print(f"  Subscription ARN: {self.subscription_arn}")
        print(
            "  NOTE: If you used a real email address, check your inbox and "
            "confirm the subscription to receive notifications."
        )

    def _step_set_display_name(self) -> None:
        """Step 3: Set the topic display name."""
        print("\nStep 3 — Set topic display name")
        display_name = "CloudWatch Alarms"
        self.sns_wrapper.set_topic_attributes(
            topic_arn=self.topic_arn,
            attribute_name="DisplayName",
            attribute_value=display_name,
        )
        print(f'  Set topic display name to "{display_name}".')
        print(
            f'  Email notifications from this topic will show "{display_name}" '
            "as the sender."
        )

    def _step_create_alarm(self, alarm_name: str) -> None:
        """Step 4: Create a CloudWatch metric alarm."""
        print("\nStep 4 — Create a CloudWatch metric alarm")
        print(f"  Creating alarm: {alarm_name}")
        # Track the alarm for cleanup from the moment this run calls
        # PutMetricAlarm, even if the call fails after the alarm is created.
        self.alarm_name = alarm_name
        # These values show a common operational alarm: average EC2 CPU above
        # 70 percent over one 5-minute period. The alarm needs no EC2 instance
        # to exist, so the scenario can run in any account.
        self.cw_wrapper.put_metric_alarm(
            alarm_name=self.alarm_name,
            alarm_description="Alarm when CPU exceeds 70 percent",
            metric_name="CPUUtilization",
            namespace="AWS/EC2",
            statistic="Average",
            period=300,
            evaluation_periods=1,
            threshold=70.0,
            comparison_operator="GreaterThanThreshold",
            alarm_actions=[self.topic_arn],
            actions_enabled=True,
            treat_missing_data="notBreaching",
        )
        print(f"  Created CloudWatch alarm: {self.alarm_name}")
        print(f"  Alarm action: Publish to SNS topic {self.topic_arn}")
        print(
            "  The alarm will trigger when CPUUtilization > 70% for "
            "1 evaluation period of 5 minutes."
        )
        print(
            "  NOTE: The alarm starts in INSUFFICIENT_DATA state until "
            "metric data is available."
        )

    def _step_wait_for_confirmation(self) -> bool:
        """
        Step 5: Wait for the email subscription to be confirmed. SNS delivers
        to an email endpoint only after the recipient confirms.

        :return: True if the subscription was confirmed, False if the wait
                 timed out or the user skipped it.
        """
        print("\nStep 5 — Wait for the email subscription to be confirmed")
        print(
            "  SNS sent a confirmation email. Open it and choose "
            '"Confirm subscription".'
        )
        print(
            f"  Waiting up to {self.confirmation_timeout:g} seconds. "
            "Press Ctrl+C to skip waiting and the test message."
        )
        checks = max(1, int(self.confirmation_timeout / self.poll_interval))
        try:
            for check in range(checks):
                attributes = self.sns_wrapper.get_subscription_attributes(
                    self.subscription_arn
                )
                if attributes.get("PendingConfirmation") == "false":
                    print("  The subscription is confirmed.")
                    return True
                if check < checks - 1:
                    self._sleep(self.poll_interval)
        except KeyboardInterrupt:
            print("\n  Skipped waiting for the confirmation.")
            return False
        print("  Timed out. The subscription is still pending confirmation.")
        return False

    def _step_publish_test(self) -> None:
        """Step 6: Publish a test notification."""
        print("\nStep 6 — Publish a test notification")
        message_id = self.sns_wrapper.publish(
            topic_arn=self.topic_arn,
            message=(
                "This test message was sent directly by Amazon SNS with the "
                "Publish action. It was not sent by the CloudWatch alarm. It "
                "shows that the topic delivers email to this address."
            ),
            subject="Test Alert - SNS Topic Delivery Check",
        )
        print("  Published test message directly to the SNS topic.")
        print(f"  Message ID: {message_id}")
        print(
            "  You should receive an email with the test message. The alarm "
            "itself has not fired."
        )

    def _step_describe_alarm(self) -> None:
        """
        Step 7: Describe the alarm and verify that it exists, that its actions
        are enabled, and that it publishes to this run's topic.

        :raises AlarmVerificationError: If the alarm is not configured to
                                        notify the topic.
        """
        print("\nStep 7 — Describe the alarm and verify its configuration")
        alarms = self.cw_wrapper.describe_alarms(alarm_names=[self.alarm_name])
        alarm = next((a for a in alarms if a.get("AlarmName") == self.alarm_name), None)
        if alarm is None:
            raise self._verification_error(
                f"No alarm found with name '{self.alarm_name}'."
            )

        actions_enabled = alarm.get("ActionsEnabled", False)
        alarm_actions = alarm.get("AlarmActions", [])
        print("  Alarm Details:")
        print(f"    Name: {alarm.get('AlarmName', 'N/A')}")
        print(f"    State: {alarm.get('StateValue', 'N/A')}")
        print(
            f"    Metric: {alarm.get('Namespace', 'N/A')} - "
            f"{alarm.get('MetricName', 'N/A')}"
        )
        print(
            f"    Condition: {alarm.get('Statistic', 'N/A')} > "
            f"{alarm.get('Threshold', 'N/A')} over "
            f"{alarm.get('EvaluationPeriods', 'N/A')} period(s) of "
            f"{alarm.get('Period', 'N/A')} seconds"
        )
        print(f"    Actions enabled: {actions_enabled}")
        print(f"    Alarm actions: {', '.join(alarm_actions)}")

        if not actions_enabled:
            raise self._verification_error("The alarm's actions are disabled.")
        if self.topic_arn not in alarm_actions:
            raise self._verification_error(
                f"The alarm does not publish to this run's topic {self.topic_arn}."
            )
        print(
            "\n  CloudWatch alarm is correctly configured to send "
            "notifications via SNS."
        )

    @staticmethod
    def _verification_error(reason: str) -> AlarmVerificationError:
        """Report a failed alarm check and return the error to raise."""
        print(f"\n  Verification failed: {reason}")
        return AlarmVerificationError(reason)

    def _cleanup(self) -> None:
        """Clean up all resources created by the scenario."""
        print("\nCleaning up resources...")
        failures = 0

        # Delete the CloudWatch alarm
        if self.alarm_name is not None:
            try:
                self.cw_wrapper.delete_alarms(alarm_names=[self.alarm_name])
                print(f"  Deleted CloudWatch alarm: {self.alarm_name}")
            except ClientError:
                failures += 1
                logger.exception("Failed to delete alarm '%s'.", self.alarm_name)

        # Remove the subscription
        if self.subscription_arn is not None:
            try:
                self.sns_wrapper.unsubscribe(subscription_arn=self.subscription_arn)
                print(f"  Removed subscription: {self.subscription_arn}")
            except ClientError:
                failures += 1
                logger.exception("Failed to unsubscribe '%s'.", self.subscription_arn)

        # Delete the SNS topic
        if self.topic_arn is not None:
            try:
                self.sns_wrapper.delete_topic(topic_arn=self.topic_arn)
                print(f"  Deleted SNS topic: {self.topic_arn}")
            except ClientError:
                failures += 1
                logger.exception("Failed to delete topic '%s'.", self.topic_arn)

        if failures == 0:
            print("  All resources cleaned up successfully.")
        else:
            print(
                f"  Cleanup finished with {failures} error(s). "
                "Check the logs and delete any remaining resources manually."
            )
```
Wrap Amazon SNS actions.  

```python
class SnsWrapper:
    """Encapsulates Amazon SNS operations for the CloudWatch alarm notification scenario."""

    def __init__(self, sns_client: Any) -> None:
        """
        Initialize the SnsWrapper.

        :param sns_client: A Boto3 Amazon SNS client.
        """
        self.sns_client = sns_client

    @classmethod
    def from_client(cls, region_name: Optional[str] = None) -> "SnsWrapper":
        """
        Create an SnsWrapper instance using a default Boto3 SNS client.

        :param region_name: The AWS Region for the client. If not given, the
                            Region from your AWS configuration is used.

        :return: An instance of SnsWrapper.
        """
        sns_client = boto3.client("sns", region_name=region_name)
        return cls(sns_client)

    def create_topic(self, topic_name: str) -> str:
        """
        Create a standard SNS topic.

        :param topic_name: The name for the new topic.
        :return: The ARN of the newly created topic.
        :raises ClientError: If the topic creation fails due to invalid parameters.
        """
        try:
            response = self.sns_client.create_topic(Name=topic_name)
            topic_arn = response["TopicArn"]
            logger.info("Created SNS topic '%s' with ARN: %s", topic_name, topic_arn)
            return topic_arn
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidParameter":
                logger.error(
                    "Invalid parameter when creating topic '%s': %s",
                    topic_name,
                    err.response["Error"]["Message"],
                )
            raise

    def subscribe(self, topic_arn: str, protocol: str, endpoint: str) -> str:
        """
        Subscribe an endpoint to an SNS topic.

        :param topic_arn: The ARN of the topic to subscribe to.
        :param protocol: The protocol for the subscription (e.g., 'email', 'sqs').
        :param endpoint: The endpoint that receives notifications.
        :return: The ARN of the subscription.
        :raises ClientError: If the subscription fails because the topic is not found.
        """
        try:
            response = self.sns_client.subscribe(
                TopicArn=topic_arn,
                Protocol=protocol,
                Endpoint=endpoint,
                ReturnSubscriptionArn=True,
            )
            subscription_arn = response["SubscriptionArn"]
            logger.info(
                "Subscribed %s endpoint '%s' to topic '%s'. Subscription ARN: %s",
                protocol,
                endpoint,
                topic_arn,
                subscription_arn,
            )
            return subscription_arn
        except ClientError as err:
            if err.response["Error"]["Code"] == "NotFound":
                logger.error(
                    "Topic '%s' not found when subscribing: %s",
                    topic_arn,
                    err.response["Error"]["Message"],
                )
            raise

    def get_subscription_attributes(self, subscription_arn: str) -> Dict[str, str]:
        """
        Get the attributes of a subscription. For an email subscription, the
        `PendingConfirmation` attribute is "true" until the recipient confirms.

        :param subscription_arn: The ARN of the subscription.
        :return: The subscription attributes.
        :raises ClientError: If the subscription is not found.
        """
        try:
            response = self.sns_client.get_subscription_attributes(
                SubscriptionArn=subscription_arn
            )
            return response["Attributes"]
        except ClientError:
            logger.exception(
                "Couldn't get attributes of subscription '%s'.", subscription_arn
            )
            raise

    def set_topic_attributes(
        self, topic_arn: str, attribute_name: str, attribute_value: str
    ) -> None:
        """
        Set an attribute on an SNS topic.

        :param topic_arn: The ARN of the topic to modify.
        :param attribute_name: The name of the attribute to set.
        :param attribute_value: The value for the attribute.
        :raises ClientError: If the topic is not found.
        """
        try:
            self.sns_client.set_topic_attributes(
                TopicArn=topic_arn,
                AttributeName=attribute_name,
                AttributeValue=attribute_value,
            )
            logger.info(
                "Set attribute '%s' to '%s' on topic '%s'.",
                attribute_name,
                attribute_value,
                topic_arn,
            )
        except ClientError as err:
            if err.response["Error"]["Code"] == "NotFound":
                logger.error(
                    "Topic '%s' not found when setting attributes: %s",
                    topic_arn,
                    err.response["Error"]["Message"],
                )
            raise

    def publish(
        self,
        topic_arn: str,
        message: str,
        subject: Optional[str] = None,
    ) -> str:
        """
        Publish a message to an SNS topic.

        :param topic_arn: The ARN of the topic to publish to.
        :param message: The message body.
        :param subject: An optional subject line for email subscriptions.
        :return: The MessageId of the published message.
        :raises ClientError: If the topic is not found.
        """
        try:
            params = {"TopicArn": topic_arn, "Message": message}
            if subject is not None:
                params["Subject"] = subject
            response = self.sns_client.publish(**params)
            message_id = response["MessageId"]
            logger.info(
                "Published message to topic '%s'. MessageId: %s",
                topic_arn,
                message_id,
            )
            return message_id
        except ClientError as err:
            if err.response["Error"]["Code"] == "NotFound":
                logger.error(
                    "Topic '%s' not found when publishing: %s",
                    topic_arn,
                    err.response["Error"]["Message"],
                )
            raise

    def unsubscribe(self, subscription_arn: str) -> None:
        """
        Remove a subscription from an SNS topic.

        :param subscription_arn: The ARN of the subscription to remove.
        :raises ClientError: If the unsubscribe operation fails.
        """
        try:
            self.sns_client.unsubscribe(SubscriptionArn=subscription_arn)
            logger.info("Unsubscribed subscription '%s'.", subscription_arn)
        except ClientError:
            logger.exception(
                "Couldn't unsubscribe subscription '%s'.", subscription_arn
            )
            raise

    def delete_topic(self, topic_arn: str) -> None:
        """
        Delete an SNS topic. This also removes all subscriptions to the topic.

        :param topic_arn: The ARN of the topic to delete.
        :raises ClientError: If the delete operation fails.
        """
        try:
            self.sns_client.delete_topic(TopicArn=topic_arn)
            logger.info("Deleted SNS topic '%s'.", topic_arn)
        except ClientError:
            logger.exception("Couldn't delete topic '%s'.", topic_arn)
            raise
```
Wrap CloudWatch actions.  

```python
class CloudWatchWrapper:
    """Encapsulates Amazon CloudWatch operations for the alarm notification scenario."""

    def __init__(self, cloudwatch_client: Any) -> None:
        """
        Initialize the CloudWatchWrapper.

        :param cloudwatch_client: A Boto3 Amazon CloudWatch client.
        """
        self.cloudwatch_client = cloudwatch_client

    @classmethod
    def from_client(cls, region_name: Optional[str] = None) -> "CloudWatchWrapper":
        """
        Create a CloudWatchWrapper instance using a default Boto3 CloudWatch client.

        :param region_name: The AWS Region for the client. If not given, the
                            Region from your AWS configuration is used.

        :return: An instance of CloudWatchWrapper.
        """
        cloudwatch_client = boto3.client("cloudwatch", region_name=region_name)
        return cls(cloudwatch_client)

    def put_metric_alarm(
        self,
        alarm_name: str,
        alarm_description: str,
        metric_name: str,
        namespace: str,
        statistic: str,
        period: int,
        evaluation_periods: int,
        threshold: float,
        comparison_operator: str,
        alarm_actions: List[str],
        actions_enabled: bool = True,
        treat_missing_data: str = "notBreaching",
    ) -> None:
        """
        Create or update a CloudWatch metric alarm.

        :param alarm_name: The name of the alarm.
        :param alarm_description: A description of the alarm.
        :param metric_name: The name of the metric to monitor.
        :param namespace: The namespace for the metric.
        :param statistic: The statistic to apply (e.g., 'Average').
        :param period: The evaluation period in seconds.
        :param evaluation_periods: The number of periods to evaluate.
        :param threshold: The threshold value for the alarm.
        :param comparison_operator: The comparison operator (e.g., 'GreaterThanThreshold').
        :param alarm_actions: A list of ARNs to notify when the alarm fires.
        :param actions_enabled: Whether actions are enabled for the alarm.
        :param treat_missing_data: How to treat missing data points.
        :raises ClientError: If the alarm creation fails due to service limits.
        """
        try:
            self.cloudwatch_client.put_metric_alarm(
                AlarmName=alarm_name,
                AlarmDescription=alarm_description,
                ActionsEnabled=actions_enabled,
                AlarmActions=alarm_actions,
                MetricName=metric_name,
                Namespace=namespace,
                Statistic=statistic,
                Period=period,
                EvaluationPeriods=evaluation_periods,
                Threshold=threshold,
                ComparisonOperator=comparison_operator,
                TreatMissingData=treat_missing_data,
            )
            logger.info("Created CloudWatch alarm '%s'.", alarm_name)
        except ClientError as err:
            if err.response["Error"]["Code"] == "LimitExceededException":
                logger.error(
                    "Alarm limit exceeded when creating '%s': %s. "
                    "Consider deleting unused alarms and retrying.",
                    alarm_name,
                    err.response["Error"]["Message"],
                )
            raise

    def describe_alarms(self, alarm_names: List[str]) -> List[Dict[str, Any]]:
        """
        Describe one or more CloudWatch alarms by name.

        :param alarm_names: A list of alarm names to describe.
        :return: A list of alarm detail dictionaries.
        :raises ClientError: If the describe operation fails due to an invalid token.
        """
        try:
            response = self.cloudwatch_client.describe_alarms(AlarmNames=alarm_names)
            alarms = response.get("MetricAlarms", list())
            logger.info("Described %d alarm(s).", len(alarms))
            return alarms
        except ClientError as err:
            if err.response["Error"]["Code"] == "InvalidNextToken":
                logger.error(
                    "Invalid pagination token when describing alarms: %s",
                    err.response["Error"]["Message"],
                )
            raise

    def delete_alarms(self, alarm_names: List[str]) -> None:
        """
        Delete one or more CloudWatch alarms.

        :param alarm_names: A list of alarm names to delete.
        :raises ClientError: If the delete operation fails.
        """
        try:
            self.cloudwatch_client.delete_alarms(AlarmNames=alarm_names)
            logger.info("Deleted alarm(s): %s", ", ".join(alarm_names))
        except ClientError:
            logger.exception("Couldn't delete alarm(s): %s", ", ".join(alarm_names))
            raise
```
+ For API details, see the following topics in *AWS SDK for Python (Boto3) API Reference*.
  + [CreateTopic](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/CreateTopic)
  + [DeleteAlarms](https://docs.aws.amazon.com/goto/boto3/monitoring-2010-08-01/DeleteAlarms)
  + [DeleteTopic](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/DeleteTopic)
  + [DescribeAlarms](https://docs.aws.amazon.com/goto/boto3/monitoring-2010-08-01/DescribeAlarms)
  + [GetSubscriptionAttributes](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/GetSubscriptionAttributes)
  + [Publish](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/Publish)
  + [PutMetricAlarm](https://docs.aws.amazon.com/goto/boto3/monitoring-2010-08-01/PutMetricAlarm)
  + [SetTopicAttributes](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/SetTopicAttributes)
  + [Subscribe](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/Subscribe)
  + [Unsubscribe](https://docs.aws.amazon.com/goto/boto3/sns-2010-03-31/Unsubscribe)

------

For a complete list of AWS SDK developer guides and code examples, see [Using Amazon SNS with an AWS SDK](sdk-general-information-section.md). This topic also includes information about getting started and details about previous SDK versions.