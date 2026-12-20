

# How the playground works

The playground runs every preview in your own AWS account. It uses two resources there, and the console sets up both for you:
+ An IAM service role named `ElementalInferencePlaygroundServiceRole`. You create it once, from the **Create preview** page, and it applies to every AWS Region. For more information, see [Permissions](playground-permissions.md).
+ A MediaConvert queue named `ElementalInferencePlaygroundQueue`. The console creates it the first time that you start a preview in a Region. Don't delete this queue. The playground lists its jobs from it.

Each preview runs a MediaConvert job in the queue that prepares the clip as short video segments. The console then creates a temporary feed in your account, with an output for each feature that you chose. It streams the segments to the feed from your browser, reads each feature's results, and deletes the feed when the preview ends.

A preview saves its clip segments and results in a folder named `ei-preview-{{run-id}}/` in your output location, so that you can reopen it later without running it again.