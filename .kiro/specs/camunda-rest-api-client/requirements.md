# Requirements Document

## Introduction

This feature delivers end-to-end Java client services that integrate with the Camunda 8 Orchestration Cluster REST API (v2). The client library provides a clean, type-safe Java abstraction over the Camunda REST API, covering the full process lifecycle: user management, process deployment, process instance management, user task orchestration, job worker operations, variable management, and incident resolution. The library targets both Self-Managed (localhost) and SaaS deployments and supports all three authentication modes offered by Camunda 8.

## Glossary

- **CamundaClient**: The top-level Java service facade that exposes all API operations and manages the HTTP connection lifecycle.
- **CamundaClientConfig**: A configuration object that holds the base URL, authentication credentials, and HTTP client settings.
- **HttpAdapter**: The internal HTTP layer responsible for executing REST calls, serializing requests, and deserializing responses.
- **AuthProvider**: A component that supplies the `Authorization` header value for each outbound request.
- **ApiResponse**: A generic wrapper returned by every client method, containing the deserialized response body and the HTTP status code.
- **ApiException**: A checked exception thrown when the Camunda API returns a non-2xx status code, carrying the RFC 9457 error payload.
- **ProcessDefinition**: A deployed BPMN process definition resource in Camunda.
- **ProcessInstance**: A running or completed instance of a ProcessDefinition.
- **UserTask**: A human-assigned task within a ProcessInstance that requires manual completion.
- **Job**: A unit of work activated by a job worker from a service task in a ProcessInstance.
- **Variable**: A named JSON value scoped to a ProcessInstance or UserTask.
- **Incident**: An error state within a ProcessInstance that requires manual resolution.
- **Deployment**: A bundle of BPMN/DMN resources uploaded to Camunda in a single operation.
- **Topology**: Metadata about the Camunda cluster's brokers, partitions, and gateway.
- **User**: An identity record in Camunda's built-in Identity service, identified by a unique username.

---

## Requirements

### Requirement 1: Client Configuration and Initialization

**User Story:** As a Java developer, I want to configure and initialize a CamundaClient with a base URL and authentication settings, so that I can connect to any Camunda 8 deployment without writing custom HTTP boilerplate.

#### Acceptance Criteria

1. THE CamundaClient SHALL accept a CamundaClientConfig containing a base URL, an authentication mode (none, basic, or OAuth2/OIDC), and optional HTTP timeout values.
2. WHEN the base URL is null or empty, THE CamundaClient SHALL throw an IllegalArgumentException with a descriptive message before any HTTP call is made.
3. WHEN the authentication mode is basic, THE CamundaClient SHALL encode the username and password as a Base64 `Authorization: Basic` header on every outbound request.
4. WHEN the authentication mode is basic and the username or password in CamundaClientConfig is null or blank, THE CamundaClient SHALL throw an IllegalArgumentException during initialization before any HTTP call is made.
5. WHEN the authentication mode is OAuth2/OIDC, THE AuthProvider SHALL obtain a bearer token from the configured token endpoint and attach it as an `Authorization: Bearer` header on every outbound request; WHEN the token is expired or within 30 seconds of expiry, THE AuthProvider SHALL refresh the token before attaching it.
6. WHEN the authentication mode is OAuth2/OIDC and the token endpoint returns a non-2xx status, THE AuthProvider SHALL throw an ApiException with the HTTP status code and a message indicating token acquisition failure before any API call is attempted.
7. WHEN the authentication mode is none, THE CamundaClient SHALL send requests without an `Authorization` header, supporting local development environments.
8. THE CamundaClient SHALL expose a `close()` method that releases all underlying HTTP connection resources.
9. WHERE a custom connect timeout is configured, THE HttpAdapter SHALL apply a connect timeout between 1 ms and 300,000 ms (5 minutes) inclusive; WHEN the configured value is outside this range, THE CamundaClient SHALL throw an IllegalArgumentException during initialization.
10. WHERE a custom read timeout is configured, THE HttpAdapter SHALL apply a read timeout between 1 ms and 300,000 ms (5 minutes) inclusive; WHEN the configured value is outside this range, THE CamundaClient SHALL throw an IllegalArgumentException during initialization.

---

### Requirement 2: Cluster Topology

**User Story:** As a Java developer, I want to retrieve the Camunda cluster topology, so that I can verify connectivity and inspect broker and partition metadata programmatically.

#### Acceptance Criteria

1. WHEN `getTopology()` is called, THE CamundaClient SHALL send a `GET /v2/topology` request and return an `ApiResponse<TopologyResponse>` with HTTP status 200 containing broker, partition, and gateway details.
2. IF the Camunda server returns a 401 status, THEN THE CamundaClient SHALL throw an ApiException with status 401 and the RFC 9457 error detail.
3. IF the Camunda server returns a 503 status, THEN THE CamundaClient SHALL throw an ApiException with status 503 and a message indicating that the service is unavailable and the client should retry after a backoff period.

---

### Requirement 3: User Management

**User Story:** As a Java developer, I want to create and manage users in Camunda's built-in Identity service, so that I can provision user accounts programmatically as part of onboarding or automation workflows.

#### Acceptance Criteria

1. WHEN `createUser(CreateUserRequest)` is called with a non-null, non-blank username, a non-null, non-blank password, a non-null, non-blank email, and any name value, THE CamundaClient SHALL send a `POST /v2/users` request with a JSON body containing those four fields and return an `ApiResponse<Void>` with HTTP status 204.
2. WHEN `createUser(CreateUserRequest)` is called and the username already exists, THE CamundaClient SHALL throw an ApiException with HTTP status 409 and the RFC 9457 `detail` field describing the conflict.
3. IF the username field in CreateUserRequest is null or blank, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
4. IF the password field in CreateUserRequest is null or blank, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
5. IF the email field in CreateUserRequest is null or blank, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
6. IF the name field in CreateUserRequest is null, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
7. THE CreateUserRequest SHALL serialize to a JSON object with exactly the fields `username`, `password`, `name`, and `email` as required by the Camunda v2 API contract.

---

### Requirement 4: Process Deployment

**User Story:** As a Java developer, I want to deploy BPMN and DMN resources to Camunda, so that I can automate the promotion of process definitions from my application.

#### Acceptance Criteria

1. WHEN `createDeployment(DeploymentRequest)` is called with one or more BPMN or DMN file resources, THE CamundaClient SHALL send a `POST /v2/deployments` multipart request and return an `ApiResponse<DeploymentResponse>` containing the deployment key and the list of deployed process definitions.
2. WHEN a deployment resource exceeds 4 MB, THE CamundaClient SHALL throw an IllegalArgumentException with a message indicating the size limit before sending the request.
3. IF the Camunda server returns a 400 status for an invalid BPMN resource, THEN THE CamundaClient SHALL throw an ApiException with status 400 and the RFC 9457 error detail.
4. IF zero resources are provided in DeploymentRequest, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
5. IF any resource in DeploymentRequest has a null or blank resource name, or null resource content, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.

---

### Requirement 5: Process Instance Management

**User Story:** As a Java developer, I want to start, query, cancel, and modify process instances, so that I can orchestrate business processes from my application.

#### Acceptance Criteria

1. WHEN `createProcessInstance(CreateProcessInstanceRequest)` is called with a non-zero process definition key or a non-blank BPMN process ID, THE CamundaClient SHALL send a `POST /v2/process-instances` request and return an `ApiResponse<ProcessInstanceResponse>` containing the process instance key.
2. IF both the process definition key is zero and the BPMN process ID is null or blank in CreateProcessInstanceRequest, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
3. WHEN `cancelProcessInstance(long processInstanceKey)` is called, THE CamundaClient SHALL send a `DELETE /v2/process-instances/{processInstanceKey}` request and return an `ApiResponse<Void>` with HTTP status 204.
4. WHEN `getProcessInstance(long processInstanceKey)` is called, THE CamundaClient SHALL send a `GET /v2/process-instances/{processInstanceKey}` request and return an `ApiResponse<ProcessInstanceResponse>`.
5. WHEN `searchProcessInstances(ProcessInstanceSearchRequest)` is called, THE CamundaClient SHALL send a `POST /v2/process-instances/search` request with the filter and pagination parameters and return an `ApiResponse<SearchResponse<ProcessInstanceResponse>>`.
6. IF the process definition key does not exist or the BPMN process ID does not match any deployed definition, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
7. IF the process instance key does not exist when cancelling, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
8. IF the process instance key does not exist when calling `getProcessInstance`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.

---

### Requirement 6: User Task Management

**User Story:** As a Java developer, I want to query, assign, complete, and update user tasks, so that I can build custom task management UIs and automate human task workflows.

#### Acceptance Criteria

1. WHEN `searchUserTasks(UserTaskSearchRequest)` is called, THE CamundaClient SHALL send a `POST /v2/user-tasks/search` request and return an `ApiResponse<SearchResponse<UserTaskResponse>>`.
2. WHEN `getUserTask(long userTaskKey)` is called, THE CamundaClient SHALL send a `GET /v2/user-tasks/{userTaskKey}` request and return an `ApiResponse<UserTaskResponse>`.
3. WHEN `assignUserTask(long userTaskKey, AssignUserTaskRequest)` is called, THE AssignUserTaskRequest SHALL carry an `allowOverride` boolean flag, and THE CamundaClient SHALL send a `POST /v2/user-tasks/{userTaskKey}/assignment` request and return an `ApiResponse<Void>` with HTTP status 204.
4. WHEN `completeUserTask(long userTaskKey, CompleteUserTaskRequest)` is called, THE CamundaClient SHALL send a `POST /v2/user-tasks/{userTaskKey}/completion` request; WHEN no variables are provided, THE CamundaClient SHALL send an empty variables map in the request body; THE CamundaClient SHALL return an `ApiResponse<Void>` with HTTP status 204.
5. WHEN `unassignUserTask(long userTaskKey)` is called, THE CamundaClient SHALL send a `DELETE /v2/user-tasks/{userTaskKey}/assignee` request and return an `ApiResponse<Void>` with HTTP status 204.
6. WHEN `updateUserTask(long userTaskKey, UpdateUserTaskRequest)` is called, THE CamundaClient SHALL send a `PATCH /v2/user-tasks/{userTaskKey}` request and return an `ApiResponse<Void>` with HTTP status 204.
7. IF the user task key does not exist for any operation that uses a `userTaskKey` path parameter (criteria 2–6), THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
8. IF a user task is already assigned when `assignUserTask` is called with `allowOverride=false`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 409.
9. WHEN `assignUserTask` is called with `allowOverride=true` and the task is already assigned, THE CamundaClient SHALL send the assignment request and return an `ApiResponse<Void>` with HTTP status 204, replacing the existing assignee.

---

### Requirement 7: Job Worker Operations

**User Story:** As a Java developer, I want to activate, complete, fail, and throw errors on jobs, so that I can implement service task workers that integrate with external systems.

#### Acceptance Criteria

1. WHEN `activateJobs(ActivateJobsRequest)` is called with a non-blank job type, a non-blank worker name, and a `maxJobsCount` of at least 1, THE CamundaClient SHALL send a `POST /v2/jobs/activation` request and return an `ApiResponse<ActivateJobsResponse>`; WHEN no jobs of the requested type are available, THE response SHALL contain an empty list.
2. IF `maxJobsCount` in ActivateJobsRequest is less than 1, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
3. WHEN `completeJob(long jobKey, CompleteJobRequest)` is called, THE CamundaClient SHALL send a `POST /v2/jobs/{jobKey}/completion` request with optional variables and return an `ApiResponse<Void>` with HTTP status 204.
4. WHEN `failJob(long jobKey, FailJobRequest)` is called with a `remainingRetries` value of 0 or greater and an error message, THE CamundaClient SHALL send a `POST /v2/jobs/{jobKey}/failure` request; WHEN an optional `retryBackOff` duration of 0 ms or greater is provided, THE CamundaClient SHALL include it in the request body; THE CamundaClient SHALL return an `ApiResponse<Void>` with HTTP status 204.
5. WHEN `throwJobError(long jobKey, ThrowJobErrorRequest)` is called with an error code and message, THE CamundaClient SHALL send a `POST /v2/jobs/{jobKey}/error` request and return an `ApiResponse<Void>` with HTTP status 204.
6. WHEN `updateJobTimeout(long jobKey, UpdateJobTimeoutRequest)` is called, THE CamundaClient SHALL send a `PATCH /v2/jobs/{jobKey}` request and return an `ApiResponse<Void>` with HTTP status 204.
7. IF the job key does not exist, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
8. IF the Camunda server returns a 400 status for invalid job activation input, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 400 and the RFC 9457 error detail.

---

### Requirement 8: Variable Management

**User Story:** As a Java developer, I want to read and update process and scope variables, so that I can inspect and modify process state from external applications.

#### Acceptance Criteria

1. WHEN `getVariable(long variableKey)` is called, THE CamundaClient SHALL send a `GET /v2/variables/{variableKey}` request and return an `ApiResponse<VariableResponse>` containing the variable name, value, and scope key.
2. WHEN `searchVariables(VariableSearchRequest)` is called, THE CamundaClient SHALL send a `POST /v2/variables/search` request with filter and pagination parameters and return an `ApiResponse<SearchResponse<VariableResponse>>`; WHEN no variables match the filter, THE response SHALL contain an empty list rather than null or an error.
3. WHEN `updateProcessInstanceVariables(long processInstanceKey, Map<String, Object> variables)` is called with a non-null, non-empty variables map, THE CamundaClient SHALL send a `PUT /v2/process-instances/{processInstanceKey}/variables` request with the variables serialized as a JSON object body and return an `ApiResponse<Void>` with HTTP status 204.
4. IF the variable key does not exist when calling `getVariable`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
5. IF the process instance key does not exist when calling `updateProcessInstanceVariables`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
6. IF the variables map passed to `updateProcessInstanceVariables` is null or empty, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
7. THE VariableResponse SHALL deserialize the variable value as a raw JSON string, preserving the original JSON type (string, number, boolean, object, array, or null) without conversion.

---

### Requirement 9: Incident Management

**User Story:** As a Java developer, I want to query and resolve incidents, so that I can build operational tooling that detects and recovers from process failures automatically.

#### Acceptance Criteria

1. WHEN `getIncident(long incidentKey)` is called, THE CamundaClient SHALL send a `GET /v2/incidents/{incidentKey}` request and return an `ApiResponse<IncidentResponse>` containing the incident type, error message, and associated process instance key.
2. WHEN `searchIncidents(IncidentSearchRequest)` is called, THE CamundaClient SHALL send a `POST /v2/incidents/search` request with filter and pagination parameters and return an `ApiResponse<SearchResponse<IncidentResponse>>`.
3. WHEN `resolveIncident(long incidentKey)` is called, THE CamundaClient SHALL send a `POST /v2/incidents/{incidentKey}/resolution` request and return an `ApiResponse<Void>` with HTTP status 204.
4. IF the incident key does not exist for `getIncident` or `resolveIncident`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.
5. IF `resolveIncident` is called on an incident that has already been resolved, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 409 and the RFC 9457 conflict detail.

---

### Requirement 10: Message Publishing

**User Story:** As a Java developer, I want to publish messages to Camunda, so that I can trigger message catch events and correlate external events with running process instances.

#### Acceptance Criteria

1. WHEN `publishMessage(PublishMessageRequest)` is called with a non-null, non-blank message name of at most 255 characters and a correlation key, THE CamundaClient SHALL send a `POST /v2/messages/publication` request and return an `ApiResponse<PublishMessageResponse>` containing the message key.
2. WHEN `correlateMessage(CorrelateMessageRequest)` is called, THE CamundaClient SHALL send a `POST /v2/messages/correlation` request and return an `ApiResponse<CorrelateMessageResponse>` containing the process instance key of the correlated instance.
3. IF the message name is null or blank for either `publishMessage` or `correlateMessage`, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
4. IF the correlation key is null or blank when calling `correlateMessage`, THEN THE CamundaClient SHALL throw an IllegalArgumentException before sending any HTTP request.
5. IF no running process instance matches the correlation key and message name when calling `correlateMessage`, THEN THE CamundaClient SHALL throw an ApiException with HTTP status 404.

---

### Requirement 11: Error Handling and Resilience

**User Story:** As a Java developer, I want consistent, structured error handling across all client operations, so that I can reliably detect and respond to API failures in my application.

#### Acceptance Criteria

1. WHEN the Camunda API returns any non-2xx HTTP status code, THE CamundaClient SHALL throw an ApiException containing the HTTP status code, the RFC 9457 `type`, `title`, `detail`, and `instance` fields.
2. WHEN the Camunda API returns a non-2xx HTTP status code and the response body is not a valid RFC 9457 JSON payload, THE CamundaClient SHALL throw an ApiException containing the HTTP status code and the raw response body as the `detail` field, with `type`, `title`, and `instance` set to null.
3. WHEN a network timeout occurs during an API call, THE CamundaClient SHALL throw an ApiException whose message contains the text "timed out" and whose `getCause()` returns the underlying timeout exception.
4. WHEN the Camunda API returns a 503 status, THE CamundaClient SHALL throw an ApiException with status 503 whose message contains the text "retry" to indicate that the client should retry after a backoff period; this criterion supplements criterion 1.
5. THE ApiException SHALL extend RuntimeException so that callers are not forced to declare checked exceptions.
6. WHEN the response body cannot be deserialized into the expected type, THE CamundaClient SHALL throw an ApiException whose message contains the text "deserialization failed" and the target class name.

---

### Requirement 12: Request and Response Serialization

**User Story:** As a Java developer, I want all request and response objects to serialize and deserialize correctly to and from JSON, so that the client faithfully represents the Camunda API contract.

#### Acceptance Criteria

1. THE HttpAdapter SHALL serialize all request objects to JSON using camelCase field names matching the Camunda v2 API contract.
2. THE HttpAdapter SHALL deserialize all response bodies from JSON into the corresponding Java model classes using camelCase field mapping.
3. WHEN a valid request object is serialized to JSON and then deserialized back into the same Java type, THE resulting object SHALL be field-by-field equal to the original, including null fields and empty collections.
4. WHEN a response JSON field is unknown to the Java model, THE HttpAdapter SHALL ignore the unknown field without throwing an exception.
5. WHEN a response JSON field that maps to a non-nullable Java model field is absent from the JSON, THE HttpAdapter SHALL set the corresponding Java field to null rather than throwing an exception.
6. WHEN a response or request object contains a date/time field, THE HttpAdapter SHALL serialize and deserialize it using ISO-8601 format (e.g., `2024-01-15T10:30:00Z`) without loss of precision.
7. THE HttpAdapter SHALL set the `Content-Type: application/json` header on all POST, PUT, and PATCH requests.
8. THE HttpAdapter SHALL set the `Accept: application/json` header on all requests.
