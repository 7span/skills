# JMeter Load Testing

Rules for creating, reviewing and debugging JMeter test plans.

## Project Structure

```
jmeter/
  test-plans/   smoke-test.jmx, load-test.jmx, stress-test.jmx, api-test.jmx
  data/         users.csv, products.csv, payloads/create-order.json
  lib/          custom plugin jars
  scripts/      run-load-test.sh, generate-report.sh
  results/      .gitkeep   (.jtl files)
  reports/      .gitkeep   (HTML reports)
  jmeter.properties
```

## Test Plan Layout

```
Test Plan
  ├── User Defined Variables      BASE_URL = ${__P(BASE_URL,localhost)}, THREADS, RAMPUP, DURATION the same way
  ├── HTTP Request Defaults
  ├── HTTP Header Manager
  ├── HTTP Cookie Manager
  ├── CSV Data Set Config
  ├── Thread Group
  │     ├── Transaction Controller (one per user flow: Login, Browse, Checkout)
  │     │     ├── HTTP Request(s)
  │     │     ├── Response Assertion
  │     │     └── Extractor (when a later request needs a value)
  │     └── Timer (think time)
  ├── View Results Tree           debug only, disable for load runs
  ├── Summary Report
  └── Backend Listener (InfluxDB)
```

## Settings

| Element | Settings |
| --- | --- |
| Thread Group (load) | 100 threads, 300 s ramp-up, scheduler on, 1800 s duration, `same_user_on_next_iteration` false. Read counts from `${THREADS}`, `${RAMPUP}`, `${DURATION}` |
| Stepped load | Ultimate Thread Group plugin: 4 rows of 25 threads, initial delay 0/60/120/180 s, startup 60 s, hold 300/240/180/120 s, shutdown 30 s |
| HTTP Request Defaults | Protocol `https`, server `${BASE_URL}`, port `${PORT}`, encoding UTF-8, implementation HttpClient4, connect timeout 5000 ms, response timeout 30000 ms |
| Think time | Gaussian Random Timer: deviation 500, offset 2000 (about 1–3 s). Uniform Random Timer (max 3000, offset 1000) when an even spread is needed. Avoid Constant Timer for load runs |
| CSV Data Set Config | `data/<name>.csv`, UTF-8, variable names listed, ignore first line true, delimiter `,`, allow quoted data true, recycle on EOF true, stop thread on EOF false, sharing mode All threads |

## Correlation

Extract every dynamic value (token, session ID, CSRF token, created IDs) and reuse it. Never hardcode them. Always set the default value to `NOT_FOUND` so a failed extraction is obvious.

| Response type | Extractor | Example |
| --- | --- | --- |
| JSON | JSON Extractor | `auth_token` ← `$.token`, match no. 1 |
| HTML | Regular Expression Extractor | `csrf_token` ← `name="csrf_token" value="(.+?)"`, template `$1$` |
| Headers or plain text | Boundary Extractor | `session_id` ← between `sessionId=` and `;` |

Use them as `Authorization: Bearer ${auth_token}`, `/api/users/${user_id}`, `{"sessionId": "${session_id}"}`.

## Assertions

Every sampler gets at least one assertion:

- **Response Assertion:** main sample only, Response Code equals `200` (or the expected code).
- **JSON Assertion:** the key field exists, e.g. `$.data.id`.
- **Duration Assertion:** 2000 ms for user-facing requests.
- **Size Assertion:** response body under 1048576 bytes, when payload size matters.

## Scripting

Use JSR223 elements with Groovy for anything the built-in elements can't do:

- **Pre-processor:** generate dynamic data (`UUID.randomUUID()`, `Instant.now()`) with `vars.put(...)`.
- **Post-processor:** parse complex JSON with `JsonSlurper` from `prev.getResponseDataAsString()`. If the expected data is missing, call `prev.setSuccessful(false)` and `prev.setResponseMessage(...)`.
- **Assertion:** validate structure with Groovy `assert` and a message per check.

Don't use JMeter functions like `${__Random()}` inside Groovy code. Use Groovy (`new Random().nextInt(...)`) instead.

## Running

Run load tests from the command line only. GUI mode is for building the plan.

```bash
jmeter -n -t test-plans/load-test.jmx \
  -JBASE_URL=staging.example.com -JTHREADS=200 -JRAMPUP=300 -JDURATION=1800 \
  -l results/results.jtl -e -o reports/html-report

jmeter -g results/results.jtl -o reports/html-report   # report from an existing .jtl
```

- Clear `results/` and `reports/` between runs.
- Give JMeter `-Xms1g -Xmx4g` heap for large tests, and watch the load generator's CPU, memory and GC so it isn't the bottleneck.

### Distributed

- Master `jmeter.properties`: `remote_hosts=slave1:1099,slave2:1099,slave3:1099`, `server.rmi.ssl.disable=true`, `mode=StrippedBatch`.
- Each worker: `jmeter-server -Djava.rmi.server.hostname=<worker-ip>`.
- Run with `-R slave1,slave2,slave3` added to the command above.

## Results Output

- **Backend Listener:** `InfluxdbBackendListenerClient`, `influxdbUrl=http://influxdb:8086/write?db=jmeter`, `application=<app-name>`, `measurement=jmeter`, `summaryOnly=false`, `samplersRegex=.*`, for live Grafana dashboards.
- **JTL** (`user.properties`): `jmeter.save.saveservice.output_format=csv`, `timestamp_format=ms`. Turn off `response_data`, `samplerData`, `requestHeaders`, `responseHeaders`. Keep `url`, `successful`, `label`, `code`, `message`, `threadName`, `time`, `connect_time`, `latency`, `bytes` on.

## Reading Results

Report throughput (req/s, should plateau, not drop), response time (average, median, p90, p95, p99), error rate, active threads (should match the ramp), connect time, latency and bandwidth.
