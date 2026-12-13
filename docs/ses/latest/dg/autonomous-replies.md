

# Answering email automatically with Autonomous Replies

Amazon Simple Email Service (Amazon SES) Autonomous Replies connects your incoming email to a reply engine that you build and run. When someone replies to an email you sent with Amazon SES, or writes to an address where you receive email, SES passes the message to your reply engine. Your reply engine reads the message and writes the answer, and SES sends that answer back in the same thread.

You can build the reply engine in one of two ways:
+ **An agent on Amazon Bedrock AgentCore**, deployed as an AgentCore harness or on AgentCore Runtime.
+ **An AWS Lambda function** that runs your own code and can call any model or service you choose.

SES handles the email side of the conversation. It matches each message to its conversation, checks that the sender is authenticated, skips automatic messages, sends the reply from your address and records the outcome. Your reply engine decides what each reply says. SES decides who receives the reply and how it's sent.

You don't have to change how you send email. For replies to email you send, SES adds a reply address to each outgoing message so that answers come back through Autonomous Replies.

**Topics**
+ [How Autonomous Replies works](autonomous-replies-how-it-works.md)
+ [Before you begin: prerequisites and considerations](autonomous-replies-prerequisites.md)
+ [Setting up Autonomous Replies with the setup wizard](autonomous-replies-setup.md)
+ [Setting up Autonomous Replies with a coding agent](autonomous-replies-agent-setup.md)
+ [The reply engine contract](autonomous-replies-reply-engine.md)
+ [Dashboard and testing](autonomous-replies-dashboard.md)
+ [Troubleshooting Autonomous Replies](autonomous-replies-troubleshooting.md)