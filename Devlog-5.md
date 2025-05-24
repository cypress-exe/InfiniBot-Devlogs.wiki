# Devlog 5: New Updates and Enhanced Features
![](resources/devlog-5/header.png "Header")

Greetings!

In this devlog, I'll be talking about the amazing updates and changes introduced with InfiniBot's new features. These changes will be most noticeable to users of InfiniBot because they directly impact the user experience. There's a lot to talk about, so let's jump right in.

## Moderation Updates

Moderation is an important part of any Discord server, and this update further enhances InfiniBot's moderation features. This update introduces the ability for users to have enhanced control over profane word filters. Users can decide not only *what* words to block but *how* to block them, giving power-users a higher level of control over their server's configurations.

![](resources/devlog-5/profanity-filter-rules.png "Profanity Filter Rules")

One of the best quality-of-life features is the new "Test" button in the dashboard. Admins can now test their filters against a specific message or word, providing an easier setup while ensuring correct funcionality.

![](resources/devlog-5/profanity-moderation-test-demo.gif "Profanity Moderation Test Demo")

The algorithm used in spam moderation has also been improved to factor in more data, thereby making it more accurate and effective. Server admins also have an option to personalize the algorithm sensitivity to their needs.

## Dashboard Revamp

The dashboard has been redesigned to be cleaner and easier to use. Menus are more streamlined now, and several bugs have been fixed. Generally, the new experience is now easier and more pleasant for new users.

**Example:**
![](resources/devlog-5/dashboard-revamp-example.png "Dashboard Revamp Example")

Additionally, with Discord's latest updates, there are even more tools for developers to make messages look more visually appealing. Perhaps there'll be another update down the line that utilizes these new features to enhance the experience even further.

## InfiniBot Help Website

In addition, InfiniBot will be getting an exciting, brand-new website to provide help-articles and other information! Much like this website for devlogs, users of InfiniBot will now be directed to a website with better formatted help-articles to bypass the limitations of Discord's embedded messages.

This website will be hosted by GitHub, meaning others can contribute to keep it maintained, providing accurate and useful information to InfiniBot's userbase.

## New Features

InfiniBot has a ton of new features that are worth mentioning. Some of the highlights include:

* **Customizable birthday messages:** Users can now customize the birthday messages sent to their members, providing a more personal touch.
![](resources/devlog-5/customizable-birthday-messages.png "Customizable Birthday Messages")
Furthermore, users can now configure what time of day InfiniBot will send the birthday message (even respecting the server's timezone), providing even further versatility and configuration.
* **Timezone support:** InfiniBot now supports timezones, making it easier to schedule events and messages. 
![](resources/devlog-5/timezone-menu.png "Timezone Menu")
This also aids in the backend to spread out scheduled tasks during downtimes.

* **Improved message customizations:** Users can now customize various messages further. In addition, the process of referencing channels has been simpified, with InfiniBot doing the conversion automatically between #channel and the <#channel_id> that Discord expects.
* **Improved invite detection:** InfiniBot's invite detection has been improved to reduce false negatives and increase its versatility.
* **Major optimizations:** There have been massive optimizations made to scheduled actions, making InfiniBot even more efficient during these peak times.

## Conclusion

These improvements and updates are a big step forward for InfiniBot. With more control over moderation, a simpler dashboard, and additional features, InfiniBot is now more powerful and user-friendly than ever before.

I'm excited to say that this update is finally almost done for internal versions. There's just a few things to finish reimplementing, and then the migration proccess can start. In the next devlog, I'll talk about the final preparations up to the release of InfiniBot's new update and the plans I have for the bot as a community project in the future.

Thanks for reading!

---

### Sources

> _Header image generated with [ChatGPT](https://www.chatgpt.com)_.   