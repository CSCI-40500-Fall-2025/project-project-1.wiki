A simple, client-side logging strategy that works entirely inside the browser. Instead of sending logs to a server, every log entry is stored in the browser’s localStorage with no backend required. Every time logAction() function is called, the log message is written both to the console and to a local log store. Each log includes a timestamp, log level (like INFO or ERROR), and a short message describing what happened. 

For the logging framework, I chose loglevel, a lightweight JavaScript logging library. I picked it because it has a simple API, it works well in a frontend environment, and I can control which log levels are shown. For example, I can turn on detailed logs during development by using the trace level, or I can limit logs to error only if I want to hide extra information. loglevel also formats logs in a readable way, and its small size fits well with a simple browser app. I use the framework mainly for writing messages to the console, and then I add my own logic to store the same messages inside localStorage.

For the logging console, I chose to build my own “log monitor” page using React. Instead of relying on an external tool, I created a password-protected page that reads logs from localStorage and displays them in a clean interface. After logging in, I can see all log messages, and the page also shows some basic statistics with a simple chart, like how many INFO, WARN, and ERROR logs have happened. This custom console gives me full control over how logs look, and I can easily add features such as sorting or filtering. It is simple, private, and works fully on the frontend.

To further enhance this, this will be moved do a database in the future instead of local storage to view across multiple users instead of locally. 

Log is currently set at the lowest 'trace' level 
[see level](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/9b1189bacaa25082f2cf55d9a4e6f0d74044d21d/front-end/src/logger.tsx)

Logging Statements: 
1. [Warning](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/9b1189bacaa25082f2cf55d9a4e6f0d74044d21d/front-end/src/logviewer.tsx)
2. [Error](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/9b1189bacaa25082f2cf55d9a4e6f0d74044d21d/front-end/src/AuthContext.tsx)
3. [Tracing](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/9b1189bacaa25082f2cf55d9a4e6f0d74044d21d/front-end/src/Pages/LoginPage/RegisterPane.tsx)
4. [Info](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/9b1189bacaa25082f2cf55d9a4e6f0d74044d21d/front-end/src/AuthContext.tsx)

Logging Console is currently in /logs when ran locally with passcode of 1234
<img width="744" height="854" alt="image" src="https://github.com/user-attachments/assets/75c8c6dc-1e6b-47fb-8534-db6e55f3e143" />
