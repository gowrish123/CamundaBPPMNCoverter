# Implementation Plan: Camunda REST API Client

## Overview

Implement a Java 11+ Maven library (`com.camunda.client`) that provides a type-safe facade over the Camunda 8 Orchestration Cluster REST API (v2). The build uses `java.net.http.HttpClient`, Jackson 2.17.x with `JavaTimeModule`, an `AuthProvider` strategy pattern, RFC 9457 error handling, jqwik 1.9.x property-based tests, and WireMock for HTTP mocking.

## Tasks

- [x] 1. Scaffold Maven project structure and core pom.xml
  - [x] 1.1 Create `pom.xml` with groupId `com.camunda`, artifactId `camunda-rest-api-client`, Java 11 source/target, and all required dependencies
    - Production: `jackson-databind` 2.17.x, `jackson-datatype-jsr310`
    - Test: `junit-jupiter` 5.11.0, `jqwik` 1.9.3, `mockito-core` 5.12.0, `wiremock-jre8` 3.0.1, `assertj-core` 3.26.3
    - Configure `maven-surefire-plugin` 3.x to include both JUnit 5 and jqwik engines
    - _Requirements: 1.1_
  - [x] 1.2 Create the full package directory tree under `src/main/java/com/camunda/client/` and `src/test/java/com/camunda/client/`
    - Subdirectories: `auth/`, `http/`, `model/common/`, `model/topology/`, `model/user/`, `model/deployment/`, `model/processinstance/`, `model/usertask/`, `model/job/`, `model/variable/`, `model/incident/`, `model/message/`, `service/`
    - _Requirements: 1.1_


- [ ] 2. Implement core infrastructure — configuration and auth
  - [ ] 2.1 Implement `CamundaClientConfig` with builder pattern
    - Immutable fields: `baseUrl`, `authProvider`, `connectTimeout` (default 10 s), `readTimeout` (default 30 s)
    - `build()` validates: non-null/non-blank `baseUrl`; timeout range [1 ms, 300 000 ms]; non-null `authProvider`
    - Throw `IllegalArgumentException` with descriptive messages on any violation
    - _Requirements: 1.1, 1.2, 1.9, 1.10_
  - [ ]* 2.2 Write property test for `CamundaClientConfig` base URL validation (Property 1)
    - **Property 1: Base URL Validation Rejects Blank Inputs**
    - **Validates: Requirements 1.2**
  - [ ]* 2.3 Write property test for connect/read timeout range validation (Property 6)
    - **Property 6: Connect and Read Timeout Range Validation**
    - **Validates: Requirements 1.9, 1.10**
  - [ ] 2.4 Implement `AuthProvider` interface and `NoAuthProvider`
    - `AuthProvider.getAuthorizationHeader()` returns `String` (nullable)
    - `NoAuthProvider` returns `null`
    - _Requirements: 1.7_
  - [ ] 2.5 Implement `BasicAuthProvider`
    - Constructor validates non-blank username and password; throws `IllegalArgumentException` otherwise
    - `getAuthorizationHeader()` returns `"Basic " + Base64(username:password)` using UTF-8
    - _Requirements: 1.3, 1.4_
  - [ ]* 2.6 Write property test for `BasicAuthProvider` header encoding (Property 2)
    - **Property 2: Basic Auth Header Encoding**
    - **Validates: Requirements 1.3**
  - [ ]* 2.7 Write property test for `BasicAuthProvider` blank credential rejection (Property 3)
    - **Property 3: Basic Auth Rejects Blank Credentials**
    - **Validates: Requirements 1.4**
  - [ ] 2.8 Implement `OAuth2AuthProvider`
    - Constructor accepts `tokenEndpoint`, `clientId`, `clientSecret`
    - Fetches token via `POST` to token endpoint using `java.net.http.HttpClient`
    - Caches token; refreshes when remaining lifetime ≤ 30 s
    - Throws `ApiException` on non-2xx token endpoint response
    - Thread-safe token caching with `synchronized` or `AtomicReference`
    - _Requirements: 1.5, 1.6_
  - [ ]* 2.9 Write property test for OAuth2 token refresh within expiry window (Property 4)
    - **Property 4: OAuth2 Token Refresh Within Expiry Window**
    - **Validates: Requirements 1.5**
  - [ ]* 2.10 Write property test for OAuth2 non-2xx token endpoint throws ApiException (Property 5)
    - **Property 5: OAuth2 Non-2xx Token Endpoint Throws ApiException**
    - **Validates: Requirements 1.6**


- [ ] 3. Implement core infrastructure — HTTP layer and serialization
  - [ ] 3.1 Implement `JacksonMapper`
    - Singleton `ObjectMapper` with `JavaTimeModule`, `WRITE_DATES_AS_TIMESTAMPS` disabled, `FAIL_ON_UNKNOWN_PROPERTIES` false, `FAIL_ON_NULL_FOR_PRIMITIVES` false, `Include.ALWAYS`
    - Public `serialize(Object)` → `String` and `deserialize(String, Class<T>)` → `T` helpers
    - Throws `ApiException` with message containing `"deserialization failed"` and target class name on `JsonProcessingException`
    - _Requirements: 12.1, 12.2, 12.4, 12.5, 12.6, 11.6_
  - [ ]* 3.2 Write property test for serialization round-trip equality (Property 16)
    - **Property 16: Serialization Round-Trip Equality**
    - **Validates: Requirements 12.1, 12.2, 12.3**
  - [ ]* 3.3 Write property test for unknown JSON fields are ignored (Property 17)
    - **Property 17: Unknown JSON Fields Are Ignored**
    - **Validates: Requirements 12.4**
  - [ ]* 3.4 Write property test for absent JSON fields map to null (Property 18)
    - **Property 18: Absent JSON Fields Map to Null**
    - **Validates: Requirements 12.5**
  - [ ]* 3.5 Write property test for ISO-8601 date/time round-trip (Property 19)
    - **Property 19: ISO-8601 Date/Time Round-Trip**
    - **Validates: Requirements 12.6**
  - [ ] 3.6 Implement `ApiResponse<T>`, `ProblemDetail`, and `ApiException`
    - `ApiResponse<T>`: final class with `body` (nullable) and `statusCode`
    - `ProblemDetail`: RFC 9457 POJO with `type`, `title`, `status`, `detail`, `instance`
    - `ApiException extends RuntimeException`: three constructors (ProblemDetail, raw body, wrapped cause); 503 message includes `"retry"`
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_
  - [ ] 3.7 Implement `HttpAdapter`
    - Owns `java.net.http.HttpClient` instance built from `CamundaClientConfig` timeouts
    - Methods: `get`, `post`, `postMultipart`, `delete`, `patch`, `put`
    - `buildRequest()` injects `Authorization` header (from `AuthProvider`), `Content-Type: application/json` on POST/PUT/PATCH, `Accept: application/json` on all requests
    - `checkStatus()` parses RFC 9457 or falls back to raw body; throws `ApiException`
    - Wraps `HttpTimeoutException` → `ApiException` with `"timed out"`; wraps `IOException`; restores interrupt on `InterruptedException`
    - `postMultipart()` builds `multipart/form-data` body manually with boundary string
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 12.7, 12.8_
  - [ ]* 3.8 Write property test for non-2xx RFC 9457 body produces structured ApiException (Property 14)
    - **Property 14: Non-2xx Response with Valid RFC 9457 Body Produces Structured ApiException**
    - **Validates: Requirements 11.1**
  - [ ]* 3.9 Write property test for non-2xx non-JSON body produces raw-detail ApiException (Property 15)
    - **Property 15: Non-2xx Response with Non-JSON Body Produces Raw-Detail ApiException**
    - **Validates: Requirements 11.2**
  - [ ]* 3.10 Write property test for required HTTP headers on all requests (Property 20)
    - **Property 20: Required HTTP Headers on All Requests**
    - **Validates: Requirements 12.7, 12.8**

- [ ] 4. Checkpoint — Ensure all infrastructure tests pass
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 5. Implement common model classes and shared search support
  - [ ] 5.1 Implement `SearchResponse<T>`, `PageRequest`, and `SortField`
    - `SearchResponse<T>`: `items` (List), `total` (long), `page` (int), `pageSize` (int); annotate with `@JsonIgnoreProperties(ignoreUnknown=true)`
    - `PageRequest`: `from` (int), `limit` (int)
    - `SortField`: `field` (String), `order` (String — `"ASC"` | `"DESC"`)
    - _Requirements: 12.1, 12.2_

- [ ] 6. Implement topology domain — models and service
  - [ ] 6.1 Implement topology model classes: `TopologyResponse`, `BrokerInfo`, `PartitionInfo`
    - All fields with Jackson annotations; `@JsonIgnoreProperties(ignoreUnknown=true)` on each class
    - _Requirements: 2.1_
  - [ ] 6.2 Implement `TopologyService`
    - `getTopology()` → `GET /v2/topology` → `ApiResponse<TopologyResponse>`
    - _Requirements: 2.1, 2.2, 2.3_
  - [ ]* 6.3 Write WireMock unit tests for `TopologyService`
    - Test: 200 success with full `TopologyResponse` body
    - Test: 401 throws `ApiException` with status 401
    - Test: 503 throws `ApiException` with message containing `"retry"`
    - _Requirements: 2.1, 2.2, 2.3_

- [ ] 7. Implement user domain — models and service
  - [ ] 7.1 Implement `CreateUserRequest` model
    - Fields: `username`, `password`, `name`, `email` with explicit `@JsonProperty` annotations
    - _Requirements: 3.7_
  - [ ] 7.2 Implement `UserService`
    - `createUser(CreateUserRequest)` validates non-blank username, password, email and non-null name; throws `IllegalArgumentException` pre-flight; sends `POST /v2/users` → `ApiResponse<Void>`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_
  - [ ]* 7.3 Write property test for `CreateUserRequest` input validation (Property 7)
    - **Property 7: CreateUserRequest Input Validation**
    - **Validates: Requirements 3.3, 3.4, 3.5, 3.6**
  - [ ]* 7.4 Write property test for `CreateUserRequest` JSON serialization (Property 8)
    - **Property 8: CreateUserRequest JSON Serialization**
    - **Validates: Requirements 3.7**
  - [ ]* 7.5 Write WireMock unit tests for `UserService`
    - Test: 204 success
    - Test: 409 conflict throws `ApiException` with status 409
    - _Requirements: 3.1, 3.2_


- [ ] 8. Implement deployment domain — models and service
  - [ ] 8.1 Implement deployment model classes: `DeploymentResource`, `DeploymentRequest`, `DeploymentResponse`, `ProcessDefinitionSummary`
    - `DeploymentResource`: `resourceName` (String), `resourceContent` (byte[])
    - `DeploymentResponse`: `deploymentKey` (long), `deployments` (List), `tenantId` (String)
    - _Requirements: 4.1_
  - [ ] 8.2 Implement `DeploymentService`
    - `createDeployment(DeploymentRequest)` validates: non-empty resource list; each resource has non-blank name and non-null content; each resource ≤ 4 MB; throws `IllegalArgumentException` pre-flight
    - Delegates to `HttpAdapter.postMultipart()` → `POST /v2/deployments` → `ApiResponse<DeploymentResponse>`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_
  - [ ]* 8.3 Write property test for deployment resource size limit (Property 9)
    - **Property 9: Deployment Resource Size Limit**
    - **Validates: Requirements 4.2**
  - [ ]* 8.4 Write WireMock unit tests for `DeploymentService`
    - Test: multipart success with `DeploymentResponse` body
    - Test: 400 invalid BPMN throws `ApiException` with status 400
    - Test: empty resources list throws `IllegalArgumentException` (no HTTP call)
    - _Requirements: 4.1, 4.3, 4.4_

- [ ] 9. Implement process instance domain — models and service
  - [ ] 9.1 Implement process instance model classes: `CreateProcessInstanceRequest`, `ProcessInstanceResponse`, `ProcessInstanceSearchRequest`
    - `ProcessInstanceResponse`: includes `OffsetDateTime startDate` and `endDate`
    - `ProcessInstanceSearchRequest`: `filter` (ProcessInstanceFilter), `page` (PageRequest), `sort` (List<SortField>)
    - Add inner `ProcessInstanceFilter` class with common filter fields
    - _Requirements: 5.1_
  - [ ] 9.2 Implement `ProcessInstanceService`
    - `createProcessInstance()`: validates non-zero key OR non-blank bpmnProcessId; throws `IllegalArgumentException` pre-flight; `POST /v2/process-instances`
    - `cancelProcessInstance(long)`: `DELETE /v2/process-instances/{key}`
    - `getProcessInstance(long)`: `GET /v2/process-instances/{key}`
    - `searchProcessInstances()`: `POST /v2/process-instances/search`
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8_
  - [ ]* 9.3 Write WireMock unit tests for `ProcessInstanceService`
    - Test: create success; cancel 204; get success; search with results; search empty list
    - Test: 404 on get/cancel/create throws `ApiException`
    - Test: both key=0 and blank bpmnProcessId throws `IllegalArgumentException`
    - _Requirements: 5.1–5.8_


- [ ] 10. Implement user task domain — models and service
  - [ ] 10.1 Implement user task model classes: `UserTaskResponse`, `UserTaskSearchRequest`, `AssignUserTaskRequest`, `CompleteUserTaskRequest`, `UpdateUserTaskRequest`
    - `UserTaskResponse`: includes `OffsetDateTime` fields for `creationDate`, `completionDate`, `dueDate`, `followUpDate`
    - `UserTaskSearchRequest`: `filter` (UserTaskFilter), `page` (PageRequest), `sort` (List<SortField>)
    - Add inner `UserTaskFilter` class
    - _Requirements: 6.1_
  - [ ] 10.2 Implement `UserTaskService`
    - `searchUserTasks()`: `POST /v2/user-tasks/search`
    - `getUserTask(long)`: `GET /v2/user-tasks/{key}`
    - `assignUserTask(long, AssignUserTaskRequest)`: `POST /v2/user-tasks/{key}/assignment`
    - `completeUserTask(long, CompleteUserTaskRequest)`: sends empty variables map if none provided; `POST /v2/user-tasks/{key}/completion`
    - `unassignUserTask(long)`: `DELETE /v2/user-tasks/{key}/assignee`
    - `updateUserTask(long, UpdateUserTaskRequest)`: `PATCH /v2/user-tasks/{key}`
    - _Requirements: 6.1–6.9_
  - [ ]* 10.3 Write WireMock unit tests for `UserTaskService`
    - Test: search, get, assign (with/without override), complete (with/without variables), unassign, update — success cases
    - Test: 404 on get/assign/complete/unassign/update throws `ApiException`
    - Test: 409 on assign with `allowOverride=false` and already-assigned task
    - _Requirements: 6.1–6.9_

- [ ] 11. Implement job worker domain — models and service
  - [ ] 11.1 Implement job model classes: `ActivateJobsRequest`, `ActivateJobsResponse`, `ActivatedJob`, `CompleteJobRequest`, `FailJobRequest`, `ThrowJobErrorRequest`, `UpdateJobTimeoutRequest`
    - `ActivatedJob`: includes `customHeaders` (Map<String,String>) and `variables` (Map<String,Object>)
    - _Requirements: 7.1_
  - [ ] 11.2 Implement `JobWorkerService`
    - `activateJobs(ActivateJobsRequest)`: validates `maxJobsToActivate >= 1`; throws `IllegalArgumentException` pre-flight; `POST /v2/jobs/activation`
    - `completeJob(long, CompleteJobRequest)`: `POST /v2/jobs/{key}/completion`
    - `failJob(long, FailJobRequest)`: includes optional `retryBackOff` when >= 0; `POST /v2/jobs/{key}/failure`
    - `throwJobError(long, ThrowJobErrorRequest)`: `POST /v2/jobs/{key}/error`
    - `updateJobTimeout(long, UpdateJobTimeoutRequest)`: `PATCH /v2/jobs/{key}`
    - _Requirements: 7.1–7.8_
  - [ ]* 11.3 Write property test for job activation count validation (Property 10)
    - **Property 10: Job Activation Count Validation**
    - **Validates: Requirements 7.2**
  - [ ]* 11.4 Write WireMock unit tests for `JobWorkerService`
    - Test: activate returns jobs list; activate returns empty list when no jobs available
    - Test: complete, fail (with retryBackOff), throw error, update timeout — 204 success
    - Test: 404 on any operation with unknown job key throws `ApiException`
    - Test: 400 on invalid activation input throws `ApiException`
    - Test: `maxJobsToActivate < 1` throws `IllegalArgumentException`
    - _Requirements: 7.1–7.8_


- [ ] 12. Implement variable domain — models, serialization, and service
  - [ ] 12.1 Implement `VariableResponse` with raw JSON value preservation
    - `value` field: `@JsonRawValue` on serialization; `@JsonDeserialize(using = RawJsonDeserializer.class)` on deserialization
    - Implement `RawJsonDeserializer` that reads the JSON token tree and returns `node.toString()`
    - `isTruncated` field mapped to JSON key `"truncated"` via `@JsonProperty`
    - _Requirements: 8.7_
  - [ ] 12.2 Implement `VariableSearchRequest` with inner `VariableFilter` class
    - `filter` (VariableFilter), `page` (PageRequest), `sort` (List<SortField>)
    - _Requirements: 8.2_
  - [ ] 12.3 Implement `VariableService`
    - `getVariable(long)`: `GET /v2/variables/{key}`
    - `searchVariables(VariableSearchRequest)`: `POST /v2/variables/search`; empty list (not null) when no matches
    - `updateProcessInstanceVariables(long, Map<String,Object>)`: validates non-null, non-empty map; throws `IllegalArgumentException` pre-flight; `PUT /v2/process-instances/{key}/variables`
    - _Requirements: 8.1–8.6_
  - [ ]* 12.4 Write property test for variable value raw JSON preservation (Property 11)
    - **Property 11: Variable Value Raw JSON Preservation**
    - **Validates: Requirements 8.7**
  - [ ]* 12.5 Write WireMock unit tests for `VariableService`
    - Test: get variable success; search with results; search returns empty list
    - Test: update variables 204 success
    - Test: 404 on get/update throws `ApiException`
    - Test: null or empty variables map throws `IllegalArgumentException`
    - _Requirements: 8.1–8.6_

- [ ] 13. Implement incident domain — models and service
  - [ ] 13.1 Implement `IncidentResponse` and `IncidentSearchRequest` with inner `IncidentFilter`
    - `IncidentResponse`: includes `OffsetDateTime creationTime`
    - _Requirements: 9.1_
  - [ ] 13.2 Implement `IncidentService`
    - `getIncident(long)`: `GET /v2/incidents/{key}`
    - `searchIncidents(IncidentSearchRequest)`: `POST /v2/incidents/search`
    - `resolveIncident(long)`: `POST /v2/incidents/{key}/resolution`
    - _Requirements: 9.1–9.5_
  - [ ]* 13.3 Write WireMock unit tests for `IncidentService`
    - Test: get, search, resolve — success cases
    - Test: 404 on get/resolve throws `ApiException`
    - Test: 409 on resolve already-resolved incident throws `ApiException`
    - _Requirements: 9.1–9.5_

- [ ] 14. Implement message domain — models and service
  - [ ] 14.1 Implement message model classes: `PublishMessageRequest`, `PublishMessageResponse`, `CorrelateMessageRequest`, `CorrelateMessageResponse`
    - _Requirements: 10.1, 10.2_
  - [ ] 14.2 Implement `MessageService`
    - `publishMessage(PublishMessageRequest)`: validates non-blank `messageName`; throws `IllegalArgumentException` pre-flight; `POST /v2/messages/publication`
    - `correlateMessage(CorrelateMessageRequest)`: validates non-blank `messageName` and non-blank `correlationKey`; throws `IllegalArgumentException` pre-flight; `POST /v2/messages/correlation`
    - _Requirements: 10.1–10.5_
  - [ ]* 14.3 Write property test for message name validation (Property 12)
    - **Property 12: Message Name Validation**
    - **Validates: Requirements 10.3**
  - [ ]* 14.4 Write property test for correlation key validation (Property 13)
    - **Property 13: Correlation Key Validation**
    - **Validates: Requirements 10.4**
  - [ ]* 14.5 Write WireMock unit tests for `MessageService`
    - Test: publish success with `PublishMessageResponse`; correlate success with `CorrelateMessageResponse`
    - Test: 404 on correlate with no matching instance throws `ApiException`
    - Test: blank messageName throws `IllegalArgumentException` for both operations
    - Test: blank correlationKey throws `IllegalArgumentException` for correlate
    - _Requirements: 10.1–10.5_


- [ ] 15. Implement `CamundaClient` facade and wire all services
  - [ ] 15.1 Implement `CamundaClient` constructor and service wiring
    - Constructor accepts `CamundaClientConfig`; instantiates `HttpAdapter`, `JacksonMapper`, and all 9 service instances
    - Implements `Closeable`; `close()` releases `HttpClient` resources
    - _Requirements: 1.1, 1.8_
  - [ ] 15.2 Delegate all public API methods to the corresponding service
    - Topology: `getTopology()`
    - Users: `createUser()`
    - Deployments: `createDeployment()`
    - Process instances: `createProcessInstance()`, `cancelProcessInstance()`, `getProcessInstance()`, `searchProcessInstances()`
    - User tasks: `searchUserTasks()`, `getUserTask()`, `assignUserTask()`, `completeUserTask()`, `unassignUserTask()`, `updateUserTask()`
    - Jobs: `activateJobs()`, `completeJob()`, `failJob()`, `throwJobError()`, `updateJobTimeout()`
    - Variables: `getVariable()`, `searchVariables()`, `updateProcessInstanceVariables()`
    - Incidents: `getIncident()`, `searchIncidents()`, `resolveIncident()`
    - Messages: `publishMessage()`, `correlateMessage()`
    - _Requirements: 2.1, 3.1, 4.1, 5.1–5.5, 6.1–6.6, 7.1–7.6, 8.1–8.3, 9.1–9.3, 10.1–10.2_
  - [ ]* 15.3 Write WireMock integration tests for `CamundaClient` end-to-end wiring
    - Test: `NoAuthProvider` sends no `Authorization` header
    - Test: `BasicAuthProvider` sends correct `Basic` header
    - Test: network timeout wraps to `ApiException` with `"timed out"` message
    - Test: deserialization failure throws `ApiException` with `"deserialization failed"` and class name
    - _Requirements: 1.7, 1.3, 11.3, 11.6_

- [ ] 16. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.


## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP; all 20 correctness properties are covered by the `*` sub-tasks
- Each task references specific requirements for traceability
- Checkpoints at tasks 4 and 16 ensure incremental validation
- Property tests use jqwik `@Property(tries = 100)` minimum; round-trip tests use 200 tries
- Unit tests use WireMock to stub HTTP responses without a live Camunda instance
- All property test files must include the tag comment: `// Feature: camunda-rest-api-client, Property {N}: {property_text}`
- `RawJsonDeserializer` must be implemented before `VariableResponse` property tests can run
- `OAuth2AuthProvider` property tests (4 and 5) require a WireMock stub for the token endpoint

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.4"] },
    { "id": 2, "tasks": ["2.2", "2.3", "2.5", "3.1", "3.6"] },
    { "id": 3, "tasks": ["2.6", "2.7", "2.8", "3.2", "3.3", "3.4", "3.5"] },
    { "id": 4, "tasks": ["2.9", "2.10", "3.7", "5.1"] },
    { "id": 5, "tasks": ["3.8", "3.9", "3.10", "6.1", "7.1", "8.1", "9.1", "10.1", "11.1", "12.1", "12.2", "13.1", "14.1"] },
    { "id": 6, "tasks": ["6.2", "7.2", "8.2", "9.2", "10.2", "11.2", "12.3", "13.2", "14.2"] },
    { "id": 7, "tasks": ["6.3", "7.3", "7.4", "8.3", "9.3", "10.3", "11.3", "12.4", "13.3", "14.3", "14.4", "15.1"] },
    { "id": 8, "tasks": ["7.5", "8.4", "11.4", "12.5", "13.3", "14.5", "15.2"] },
    { "id": 9, "tasks": ["15.3"] }
  ]
}
```
