# Devlog 3: Improved Message Logs and Codebase
![](resources/devlog-3/header.png "Header")

Greetings!

In the [previous devlog](Devlog-2.md), I talked about the major enhancements made to InfiniBot's database system. In this devlog, I'll be discussing the exciting developments that are making message logging more useful than ever! But first, a brief update on the reorganization of the codebase.

## Streamlining the Codebase

The outdated project file system was getting more and more disorganized and challenging to use. I've divided the codebase into smaller, easier-to-manage modules in order to fix this. Now that each feature is housed in its own file, updating and maintaining the bot is simpler.

![](resources/devlog-3/project-structure.png "Project Structure")

Modularizing the codebase has several benefits. Since every feature is now separate from the others, it is simpler to find and address problems. Additionally, it allows for more efficient development and testing, since individual features can be worked on separately.

## Enhanced Message Logging and Caching
![](resources/devlog-3/message-logging-header.png "Message Logging Header")

One of the largest improvements offered by the new project structure and database is the optimization of message caching and logging. In the old system, message logging was limited by having a hard cap for the total number of messages stored across all guilds. As InfiniBot grew, this meant that each guild's message logging data decreased.

The new system is much more robust. By enabling up to 1,000 messages per server to be cached for up to 7 days, message logging is now much more consistent and reliable. This is a radical improvement over the current system, and I look forward to the impact it will have on the user experience. 

![](resources/devlog-3/message-logging-screenshot.png "Message Logging Screenshot")

The new system carefully manages the limited message storage. If a channel is deleted, InfiniBot will automatically discard all messages from that channel, allowing more relevant messages to be stored instead. In addition, InfiniBot will check every night if there are any messages that are old enough to be deleted, or if a single server has over 1,000 messages stored, in which case it deletes some of the oldest ones to ensure that InfiniBot's storage doesn't become overloaded. This is all made possible by the new SQL database, which can efficiently do these maintenance queries on scale.

The new database storage system for message logging has been tested carefully and throughoughly under load, provoking confidence that it will work seamlessly when deployed.

![](resources/devlog-3/message-logging-screenshot-with-media.png "Message Logging Screenshot With Media")

Finally, the logging messages have also been slightly updated to contain more useful information and handle edge-cases better. It's important to note that although there have been some improvements to the storage length of images and files, they won't be stored for as long as text will be.

## Easier Deployment with Docker Containers
![](resources/devlog-3/docker-header.png "Docker Header Image")
Another noteworthy advancement is the use of Docker containers for simpler deployment and management. Using Docker, the bot's code and its dependencies are bundled entirely into a single container, which simplifies deployment and management in various environments. This will eliminate most of the hassle in the process of pushing the code from the development branch to production, since Docker ensures that environments remain absolutely identical.

## What's Next?

In the next devlog, I'll be discussing some of the new error handling features coming in this update, which will enable a better user experience with more options on the support side to fix errors and diagnose issues, possibly before they even effect anyone.

Thanks for reading, and I hope you're as excited as I am about the improvements coming to InfiniBot!

---

### Sources

> _Docker header image sourced from [atatus](https://www.atatus.com/blog/extracting-the-docker-hosts-ip-address-within-a-docker-container/)_.  
> _Page Header, and Message Logging Header images generated with [ChatGPT](https://www.chatgpt.com)_.