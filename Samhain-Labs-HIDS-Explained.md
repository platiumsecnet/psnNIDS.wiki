Samhain Labs HIDS Explained
---

# 1. What is Samhain Labs HIDS
Samhain is probably the only HIDS open-source that gives OSSEC a run for its money. But it’s very much the case of “same but different” when comparing the two. Samhain has the same client/server architecture but doesn’t require it as OSSEC does. The agent itself has a variety of output methods, one being a central log repository but includes others like Syslog, Email, and RDBMS. There is even an option to use Samhain as a standalone application on a single host.

Another important difference is where analysis occurs. Unlike OSSEC, the processing occurs on the client itself, which has operational implications. From a practical point of view, care must be taken it doesn’t overload a busy server and interfere with operations.  From the security point of view, having the brains on the endpoint invites hackers to deactivate the tool so warnings aren’t issued.

# 2. Features
1. Harder to install
2. Windows clients require Cygwin
3. Great FIM functionality
4. More flexible client
5. Okay community support
6. File integrity monitoring (FIM)
7. Log file monitoring and analysis
8. Rootkit detection
9. Port monitoring
10. Detection of rogue SUID executables and hidden processes
11. Multi-platform support
12. Centralized logging and maintenance
13. Client/Server architecture (mostly)
14. Variety of output methods (e.g. syslog, email RDBMS)
15. Can be used as a standalone application on a single host
