# k6 Performance Testing

Rules for writing, reviewing and debugging k6 load tests.

## Project Structure

```
k6/
  scripts/      smoke-test.js, load-test.js, stress-test.js, spike-test.js, soak-test.js
  scenarios/    api-scenarios.js, user-flows.js
  utils/        helpers.js, auth.js, data-generators.js
  data/         users.csv, payloads.json
  thresholds/   default-thresholds.js
  config/       environments.js
  results/      .gitkeep
```

## Script Rules

1. Every script sets `thresholds`. A test without them has no pass/fail result.
2. Read the base URL from the environment: `const BASE_URL = __ENV.BASE_URL || 'http://localhost:3000';`. Never hardcode URLs or credentials.
3. Wrap each user flow (Homepage, Login, Checkout) in `group()`.
4. Run `check()` on every response: status code, plus one content check (token present, body field, title).
5. Add think time after each group: `sleep(Math.random() * 3 + 1)` (1–4 s).
6. Log in once in `setup()` and pass the token to the default function. Clean up test data in `teardown()`.
7. Load test data with `SharedArray` and `open()` in the init context, never inside the default function. Parse CSV with `papaparse` from `https://jslib.k6.io/papaparse/5.1.1/index.js`.
8. Add custom metrics only for something the built-ins don't measure: `Rate('errors')` for failed checks, `Trend('<flow>_duration')` for a key flow.
9. Ramp up and down with `stages`. Never start at full load.
10. Tag requests that need separate analysis.

## Default Thresholds

```javascript
thresholds: {
  http_req_duration: ['p(95)<500', 'p(99)<1000'],
  http_req_failed: ['rate<0.01'],
  errors: ['rate<0.05'],            // custom Rate, if used
  login_duration: ['p(95)<800'],    // custom Trend, if used
},
```

## Test Types

| Type   | Stages                                                                                   | Thresholds                            |
| ------ | ---------------------------------------------------------------------------------------- | ------------------------------------- |
| Smoke  | `vus: 1, duration: '1m'`, hit `/api/health`                                              | p(99)<1500, failed rate<0.01          |
| Load   | 5m → 100, hold 10m, 5m → 0                                                               | p(95)<500, failed rate<0.01           |
| Stress | 2m ramp + 5m hold at 100, 200, 300, 400 VUs, then 10m → 0                                | p(95)<1000, failed rate<0.05          |
| Spike  | 1m → 10, 10s → 500, hold 3m, 10s → 10, hold 3m (recovery), 1m → 0                        | Watch recovery, no fixed threshold    |
| Soak   | 5m → 50, hold 4h, 5m → 0                                                                 | p(95)<500, failed rate<0.01           |

Run a smoke test first to prove the script works before running at scale.

## Mixed Traffic (Scenarios)

When different flows have different traffic shapes, use `scenarios` with `exec` pointing to an exported function per flow:

| Flow type                         | Executor                | Settings                                          |
| --------------------------------- | ----------------------- | ------------------------------------------------- |
| Browsing (user count matters)     | `ramping-vus`           | `stages`, `gracefulRampDown: '30s'`               |
| Transactions (request rate matters) | `constant-arrival-rate` | `rate`, `timeUnit: '1s'`, `preAllocatedVUs`, `maxVUs` |
| Background checks                 | `constant-vus`          | `vus`, `duration`                                 |

Set per-scenario thresholds with the scenario tag, e.g. `'http_req_duration{scenario:checkout_flow}': ['p(95)<800']`.

## Template

```javascript
import http from 'k6/http';
import { check, group, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:3000';
const errors = new Rate('errors');
const JSON_HEADERS = { 'Content-Type': 'application/json' };

export const options = {
  stages: [
    { duration: '5m', target: 100 },
    { duration: '10m', target: 100 },
    { duration: '5m', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'],
    http_req_failed: ['rate<0.01'],
    errors: ['rate<0.05'],
  },
};

export function setup() {
  const res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
    email: __ENV.TEST_EMAIL, password: __ENV.TEST_PASSWORD,
  }), { headers: JSON_HEADERS });
  return { token: res.json('token') };
}

export default function (data) {
  const params = { headers: { ...JSON_HEADERS, Authorization: `Bearer ${data.token}` } };

  group('Profile', () => {
    const res = http.get(`${BASE_URL}/api/users/me`, params);
    const ok = check(res, {
      'status is 200': (r) => r.status === 200,
      'has user id': (r) => r.json('id') !== undefined,
    });
    errors.add(!ok);
  });

  sleep(Math.random() * 3 + 1);
}
```

## Running

```bash
k6 run -e BASE_URL=https://staging.example.com scripts/load-test.js
k6 run --out json=results/output.json scripts/load-test.js     # save for analysis
k6 run --out influxdb=http://localhost:8086/k6 scripts/load-test.js
k6 cloud scripts/load-test.js
```

Never run load tests against production without approval from the ops team.

## Reading Results

Report `http_req_duration` (p50, p90, p95, p99), `http_req_failed`, `http_reqs` (req/s), `checks` pass rate and `vus`, alongside server-side metrics. Patterns to call out:

- Response time rises with VUs: capacity limit.
- Error rate jumps at a specific VU count: breaking point.
- Memory climbs steadily during a soak test: memory leak.
- Response time plateaus, then spikes: thread or connection pool exhaustion.
