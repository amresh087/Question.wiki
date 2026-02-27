

<h1>Azure Authentication for Microservices</h1>

<h2>1. Overview</h2>
<p>
This document explains how to implement authentication and authorization for
microservices using Azure native services, replacing a custom auth-service.
</p>

<h3>Current State</h3>
<ul>
  <li>user-service</li>
  <li>cloud-gateway-service</li>
  <li>auth-service (custom JWT)</li>
</ul>

<h3>Target State</h3>
<ul>
  <li>Azure-managed authentication</li>
  <li>No custom auth-service</li>
  <li>JWT validation at gateway</li>
  <li>Zero Trust security</li>
</ul>

<hr>

<h2>2. Target Architecture</h2>

<pre>
Client
  |
  v
Azure Active Directory
  |
  v
Cloud Gateway (JWT Validation)
  |
  v
User Service / Other Microservices
</pre>

<p>
<strong>Key Principle:</strong>
:contentReference[oaicite:0]{index=0}
acts as the central authentication provider and replaces auth-service.
</p>

<hr>

<h2>3. Core Azure Components</h2>

<table border="1">
  <tr>
    <th>Component</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Azure Active Directory</td>
    <td>User authentication, OAuth2, OpenID Connect, JWT issuance</td>
  </tr>
  <tr>
    <td>Azure API Management</td>
    <td>Optional API gateway, JWT validation, throttling</td>
  </tr>
  <tr>
    <td>Azure Kubernetes Service</td>
    <td>Runs microservices</td>
  </tr>
  <tr>
    <td>Azure Managed Identity</td>
    <td>Service-to-service authentication</td>
  </tr>
  <tr>
    <td>Azure Key Vault</td>
    <td>Secrets and certificates</td>
  </tr>
</table>

<hr>

<h2>4. Authentication Responsibility Model</h2>

<h3>Handled by Azure AD</h3>
<ul>
  <li>User login</li>
  <li>Password and MFA</li>
  <li>JWT token issuance</li>
  <li>Token signing and key rotation</li>
</ul>

<h3>Handled by Microservices</h3>
<ul>
  <li>JWT validation</li>
  <li>Authorization using scopes</li>
  <li>Business logic</li>
</ul>

<hr>

<h2>5. App Registration Strategy</h2>

<p>
Azure authentication is based on App Registrations.
Two app registrations are required.
</p>

<h3>5.1 Backend API App Registration (user-service)</h3>

<p>Expose API and create scope:</p>

<pre>
api://user-service/read
</pre>

<p>
Meaning: Any client with this scope can call user-service.
</p>

<h3>5.2 Client App Registration</h3>

<p>Represents frontend, mobile app, or Postman.</p>

<pre>
user-service/read
</pre>

<hr>

<h2>6. OAuth2 Token Flow</h2>

<pre>
Client
 → Azure AD Login Page
 → User authenticates
 → Azure AD issues JWT access token
</pre>

<h3>Sample JWT (Decoded)</h3>

<pre>
{
  "iss": "https://login.microsoftonline.com/&lt;tenant-id&gt;/v2.0",
  "aud": "api://user-service",
  "scp": "read",
  "sub": "user-id",
  "exp": 1710000000
}
</pre>

<p>
Tokens are signed by Microsoft. Services never generate tokens.
</p>

<hr>

<h2>7. cloud-gateway-service</h2>

<h3>Responsibilities</h3>
<ul>
  <li>Validate JWT signature</li>
  <li>Verify issuer and expiry</li>
  <li>Enforce authorization rules</li>
</ul>

<h3>Gateway Configuration</h3>

<pre>
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://login.microsoftonline.com/&lt;tenant-id&gt;/v2.0
</pre>

<h3>Authorization Mapping</h3>

<pre>
scp: read → SCOPE_read
</pre>

<hr>

<h2>8. Why Validate JWT at Gateway?</h2>

<h3>Without Gateway Validation</h3>
<ul>
  <li>Security duplicated in every service</li>
  <li>Harder to manage</li>
</ul>

<h3>With Gateway Validation</h3>
<ul>
  <li>Single enforcement point</li>
  <li>Consistent security</li>
</ul>

<hr>

<h2>9. user-service Security (Zero Trust)</h2>

<p>
Even after gateway validation, user-service validates JWT again.
</p>

<pre>
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://login.microsoftonline.com/&lt;tenant-id&gt;/v2.0
</pre>

<hr>

<h2>10. Service-to-Service Authentication</h2>

<pre>
user-service → order-service
</pre>

<h3>What NOT to Do</h3>
<ul>
  <li>Do not forward user JWT</li>
  <li>Do not use shared secrets</li>
</ul>

<h3>Azure Managed Identity</h3>

<p>
Each service has its own Azure identity.
</p>

<pre>
DefaultAzureCredential credential =
    new DefaultAzureCredentialBuilder().build();
</pre>

<hr>

<h2>11. Secrets Management</h2>

<table border="1">
  <tr>
    <th>Secret</th>
    <th>Storage</th>
  </tr>
  <tr>
    <td>Database password</td>
    <td>Azure Key Vault</td>
  </tr>
  <tr>
    <td>API keys</td>
    <td>Azure Key Vault</td>
  </tr>
</table>

<p>
Secrets must never be stored in Git, YAML files, or Docker images.
</p>

<hr>

<h2>12. Security Principles Applied</h2>

<ul>
  <li>Central Authentication – Azure AD</li>
  <li>Zero Trust – JWT validation everywhere</li>
  <li>Least Privilege – OAuth scopes</li>
  <li>No Secrets – Managed Identity</li>
  <li>Defense in Depth – Gateway + service validation</li>
</ul>

<hr>

<h2>13. Interview-Ready Summary</h2>

<p>
We replaced a custom auth-service with Azure AD.
Authentication is centralized, JWTs are issued by Azure,
validated at the gateway, and microservices act as OAuth2 resource servers.
Service-to-service communication uses Managed Identity.
</p>

