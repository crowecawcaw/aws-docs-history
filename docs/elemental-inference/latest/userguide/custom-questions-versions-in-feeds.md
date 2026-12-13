

# How a feed uses a question set version

In a contextual metadata output, you name a question set and a version separately for shots and for scenes. The version is either `DRAFT` or a published version number. The shot and scene questions can come from different question sets, from different versions of the same set, or from the same version.

A feed that uses a published version always gets answers to the same questions, because a published version never changes. After you edit `DRAFT`, or update the feed to use a different version, a running feed can keep answering with the earlier questions. This applies to shots and scenes whose media the feed receives after the change, not only to a shot or scene that was already in progress.

The configuration of a feed, which `get-feed` returns, shows the version that the feed is set to use. That isn't necessarily the version that produced an answer. To find out which questions produced an answer, check the `questionSetVersion` and `sha256` fields in the `customQuestions` object of that answer. For more information, see [Interpreting the answers](custom-questions-interpret.md).

We recommend that you use a published version in production, for stable and reproducible answers. Use `DRAFT` while you develop and test your questions.