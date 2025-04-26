# Devlog 2: Behind the Scenes: InfiniBot's Database Overhaul
![](resources/devlog-2/header.png "Header")

Greetings!

In [first devlog](Devlog-1.md), I described the major update that will be coming to InfiniBot and emphasized the notable advancements being made to the bot's architecture, performance, and dependability. In this devlog, I'll go into greater detail about the new database system, which is one of the update's most important components.

## The Old Way: Querying a Text File
InfiniBot used to store its data in a text file. The bot would read the entire file, parse its contents, and then use delimiters to extract the pertinent data each time it needed to retrieve or update information. As the bot's size increased, this method not only became ineffective but also slowed InfiniBot down and required more resources.

__Example of Old Database__
> ![](resources/devlog-2/old-db.png "An example of the old, cluttered database structure.")

This meant that even basic tasks would demand a lot of processing power for large-scale bots like InfiniBot, which would cause latency and performance problems. It was obvious that a change was desperately needed, because the previous system just wasn't built to meet the demands of an expanding user base.

## The New Database System

![](resources/devlog-2/sql-banner.png "A banner that mentions SQL databases.")

For InfiniBot, the new database system is revolutionary. The bot's performance, scalability, and dependability have all improved dramatically from being migrated over to a SQLite database. The bot can now handle a significantly higher volume of requests thanks to the new system's more effective data retrieval and storage, which also lessens the bot's workload.

The new database system's capacity to manage multiple concurrent requests is one of its main advantages. When several requests were made at once using the outdated text file method, InfiniBot would frequently become bottlenecked. In contrast, the new database system can easily manage several requests, which lowers latency and boosts performance. To put it another way, "application timed-out" errors should be a thing of the past.

## Write-Ahead Logging (WAL) and Asynchronous Commits
Asynchronous commits and write-ahead logging (WAL) are other features of the new database system. The database can record changes using the WAL technique before they are actually written to disk. By guaranteeing that modifications are preserved in the case of a failure, this method increases data reliability.

![](resources/devlog-2/wal-diagram.png "A diagram of how WAL works.")

Asynchronous commits go one step further by enabling the database to continue handling requests while the changes are being written to disk. This lessens the effect of write operations on performance, allowing InfiniBot to process a large number of requests without compromising speed or stability.

## Efficient Database Requests
The way InfiniBot responds to database requests is another noteworthy enhancement. In the past, whenever something needed to be checked or changed, the bot would frequently ask for all of a server's data. In addition to being ineffective, this strategy resulted in pointless database queries.

![](resources/devlog-2/lazy-loading.png "A high-level graphic of lazy-loading.")

The new system takes a far more focused approach. InfiniBot now only requests the information that's actually needed, reducing the load on the database and improving performance. Furthermore, the bot no longer makes multiple database requests for each and every message sent, which enhances performance and lowers latency even more. This approach also uses lazy loading to significantly increase performance and decrease the bot's memory footprint. The bot now only loads the information when it is truly required, as opposed to loading all the information for a server or feature when it is first created.

## Codebase Security and Reliability
The new database system was an important turning point in InfiniBot's development, and took nearly half a year to develop and test. This code is absolutely foundational to InfiniBot's entire codebase, so it had to be designed with the utmost care, since a single bug could result in thousands of users' data being lost forever.

However, even with the hard work of a database out of the way, the entire codebase now needed to be rebuilt in order to properly communicate with the new database. I took this opportunity to redesign the codebase and build several improvements into the fundumental structure of the bot, which I discuss in future devlogs.

## Next Devlog
In the next devlog, I'll reveal one of the new, exciting features coming in this update. I'll also describe the code refactorizations and how they're simplifying the bot's upkeep and updates.

Thanks for bearing with me on this devlog. This one was a bit more technical than I would have liked it to be, but I just cannot overstate the improvements of a SQL-based async database and the implications it has for InfiniBot.

Cheers,

---
### Sources
> _WAL description image sourced from [intel](https://www.intel.com/content/www/us/en/developer/articles/technical/optimizing-write-ahead-logging-with-intel-optane-persistent-memory.html)_.  
> _Header, SQL, and Lazy-Loading image generated with [ChatGPT](https://www.chatgpt.com)_.