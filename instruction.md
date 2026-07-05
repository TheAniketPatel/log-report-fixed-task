You'll find an Apache-style access log at /app/access.log in the working directory. Take a
look at the traffic and summarize what happened — how many requests came in, how many
distinct clients were involved, and which page was requested most.

Write your findings to the absolute path /app/report.json as a single JSON object. For your
work to be accepted, the file must meet all of the following:

1. It is saved at /app/report.json and is a single valid JSON object.
2. It has an integer field "total_requests" equal to the total number of request lines in the log.
3. It has an integer field "unique_ips" equal to the number of distinct client IP addresses that made requests (the client IP is the first field on each log line).
4. It has a string field "top_path" equal to the request path (the URL path from the request line) that appears most often across all requests.
