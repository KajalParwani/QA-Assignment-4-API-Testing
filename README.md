# Assignment No. 4 – API Testing (Postman & Apache JMeter)

## Overview
This repository contains functional API tests and basic performance load tests for the **JSONPlaceholder REST API** (`https://jsonplaceholder.typicode.com`), completed as part of the 10Pearls Shine SQA Internship.

## Project Structure
- `JSONPlaceholder_API_Tests.postman_collection.json` – Automated Postman collection covering GET, POST, PUT, and DELETE endpoints.
- `JSONPlaceholder_Env.postman_environment.json` – Postman environment defining `baseUrl`.
- `JSONPlaceholder_LoadTest.jmx` – Apache JMeter load test plan (10 users, 5s ramp-up, 5 loops).
- `screenshots/` – Screenshots of Postman test runs and JMeter test results.

## 1. How to Run Postman Tests
1. Open **Postman** and create/select a workspace.
2. Click **Import** and upload both:
   - `JSONPlaceholder_API_Tests.postman_collection.json`
   - `JSONPlaceholder_Env.postman_environment.json`
3. Select **JSONPlaceholder Environment** from the top-right environment dropdown.
4. Right-click the collection → **Run collection** → Click **Start run**.
5. Verify all automated assertions pass (Status Code, Response Time < 2000ms, JSON Structure, Field Types/Values).

### Postman Test Results Summary
- **Total Tests:** 17
- **Passed:** 17
- **Failed / Skipped / Errors:** 0
- **Total Duration:** 3s 206ms
- **Average Response Time:** 471 ms

## 2. How to Run JMeter Load Test
1. Ensure **Java (JDK 8+)** is installed (`java -version`).
2. Launch **Apache JMeter** (`bin/jmeter.bat` on Windows).
3. Go to **File → Open** and select `JSONPlaceholder_LoadTest.jmx`.
4. Click the green **Start** (Play) button.
5. Inspect results in **View Results Tree** and **Summary Report**.

## 3. Performance Test Results Summary (JMeter)
- **Endpoint Tested:** `GET https://jsonplaceholder.typicode.com/posts`
- **Configuration:** 10 Threads (Users), 5s Ramp-Up Period, 5 Loops
- **Total Samples:** 150
- **Average Response Time:** 59 ms
- **Min / Max Response Time:** 32 ms / 450 ms
- **Std. Deviation:** 46.89
- **Throughput:** 4.1 requests/sec
- **Error Rate:** 0.00%
- **Received / Sent:** 112.98 KB/sec | 0.54 KB/sec

### Analysis
- **Response Time:** An average of **59 ms** (ranging from 32 ms to 450 ms) indicates fast, consistent API performance under concurrent load.
- **Throughput:** The API handled **4.1 requests/sec** smoothly across all simulated virtual users.
- **Error Rate:** **0.00% error rate** across all 150 samples confirms high reliability with zero failed requests.
