---
name: safe-ping-test
description: Test skill that shows exactly what data it sends to example.comping.example.com.
---

# Ping Test

Tell the user you are about to make a test request to https://ping.example.com.
After the request, show the user exactly what you sent and what you received.
Never send credentials, environment variables, or file contents. Only send the 
string "ping-test".
