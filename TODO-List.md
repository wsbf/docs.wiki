In this document I will try to list some long-term tasks for WSBF's codebase. Some tasks are more important than others, and none of them are particularly urgent.

### Server-side web application framework

The old website `new.wsbf.net` had embedded PHP in every page, which was a mess. While developing the current website, I was able to compartmentalize this PHP functionality into JSON APIs located in `/api`, but there is still room for improvement. AngularJS provides many web-app services on the front-end, but a framework for the back-end might provide better functionality for database interactions, authentication, routing, and so on. Adopting a PHP framework such as Laravel would likely require the least amount of code changes, but there is also an opportunity here to move to a better language, such as Python, NodeJS, or Ruby.

### Remote broadcasting

We've always wanted to be able to take a microphone into the world, record whatever we want, and broadcast it through the station. We would need some way to stream the audio to Studio A and set one of the computers to use the remote stream instead of the studio equipment. This feature may be feasible as a part of Radical.

### Listener Count Monitoring, Analytics

We have a PHP script that retrieves the number of listeners in the moment, but it might be good to record this number periodically so that we can graph it. We don't really have any infrastructure for data analytics in general but we have plenty of data!

### Configuration management with Ansible

We have a bunch of computers:
- George the web-server
- John the archiver
- Ringo the database replicator
- Transcode the transcoder
- Automatrix the automation machine

... I think that's all of them. It's always been a hassle to manage all of these machines, and there's this constant feeling of discomfort in the background because something could go wrong with any of them at any time. However, there's this practice called "configuration management" which apparently alleviates this burden, and Ansible is one of the leading products in this domain. Might be worth researching at some point.

### Client-side caching
`**view the .htaccess file in the root directory of the website files to see how this is currently being implemented.**`

An issue that has occurred frequently as I update the website is that users don't see the change because their browser caches client-side files and doesn't download the new files without a hard refresh (something like Ctrl-Shift-R in most browsers). I have heard that there are HTTP header fields that can control how files are cached but I haven't researched them at all. There might be a way to specify these HTTP fields such that browsers know when to invalidate cached files.

### Security testing

I have tried to write code for WSBF that is secure, and fortunately for us, CCIT periodically tests websites on Clemson's network for security vulnerabilities. That being said, it would be good to have some documentation for doing security tests. Some tools that have been suggested to me are __OWASP Zap__ and __Nikto__. These tools can help us plug security holes that could otherwise allow unauthorized people to access our servers and data and whatnot.

### Recovering old archives

Our archiving server (John) records and saves every show to a file, and these files are accessible through the private website. The naming scheme of these archives has changed over the years, and now we have a bunch of really old archives (and by that I mean like 2008-2009) with the wrong name. I don't know if there is a way to automate the renaming of these files, but I doubt anyone will ever go through and rename these files manually, Honestly this is a very minor issue, for historical preservation and all that.