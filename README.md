# 🔐 FHIR API Key Management Guide
Generated on: 2025-01-24T23:27:00+05:30

## 📁 Files in this directory:

### 🔑 `.env`
- **Purpose**: Main environment configuration file
- **Contains**: All API keys, secrets, and configuration
- **Usage**: Copy to your deployment environment
- **Security**: Store securely, never commit to version control

### 🏥 `hospital_system_config.json`
- **Purpose**: Client configuration for hospital EMR systems
- **Contains**: API key, endpoints, OAuth configuration
- **Usage**: Distribute to hospital system developers

### 📋 API Keys Registry (to be generated)
- **Purpose**: Server-side validation of API keys
- **Contains**: Hashed API keys and permissions
- **Security**: Keep private, never share

## 🔐 Key Types and Usage

### 1. **JWT Secret Key**
```bash
# Generate secure JWT key (64+ characters)
JWT_SECRET_KEY=your-super-secure-jwt-secret-key-here-min-64-chars
```
- **Used for**: Signing and verifying JWT tokens
- **Security**: Must be unique and complex
- **Rotation**: Change regularly for security

### 2. **OAuth 2.0 Credentials**
```bash
OAUTH_CLIENT_ID=your-oauth-client-id
OAUTH_CLIENT_SECRET=your-oauth-client-secret
```
- **Used for**: Client authentication and authorization
- **Grant Types**: `client_credentials`, `authorization_code`
- **Scope**: Defines what endpoints client can access

### 3. **ABHA Integration Keys**
```bash
ABHA_CLIENT_ID=abha_your-client-id
ABHA_CLIENT_SECRET=abha-your-client-secret
ABHA_API_KEY=abha-your-api-key
```
- **Used for**: Ayushman Bharat Health Account integration
- **Get from**: ABHA developer portal
- **Purpose**: Patient data access and consent management

### 4. **ICD-11 API Credentials**
```bash
ICD11_CLIENT_ID=icd11_your-client-id
ICD11_CLIENT_SECRET=icd11-your-client-secret
```
- **Used for**: WHO ICD-11 terminology access
- **Get from**: WHO ICD-11 API registration
- **Purpose**: Disease classification and mapping

### 5. **API Keys (for external clients)**
```json
{
  "api_key": "your-api-key-here",
  "permissions": ["read", "write"],
  "expires_at": "2026-01-24T23:27:00+05:30"
}
```
- **Used for**: Simple API access without OAuth
- **Validation**: Server validates against registry
- **Rotation**: Set expiry dates and monitor usage

## 🚀 How to Use These Keys

### Step 1: Environment Setup
```bash
# Copy environment file
cp keys/.env .env

# Edit with your actual values
nano .env

# Load environment variables
source .env
```

### Step 2: Generate Production Keys
```bash
# Use the key generator script
python key_generator.py

# Or generate specific keys
python -c "from key_generator import KeyGenerator; g = KeyGenerator(); g.save_all_keys()"
```

### Step 3: Client Integration

#### For Hospital Systems:
```python
import requests
import json

# Load client configuration
with open('keys/hospital_system_config.json', 'r') as f:
    config = json.load(f)

# Authenticate with API key
headers = {
    'Authorization': f'Bearer {config["api_key"]}',
    'Content-Type': 'application/json'
}

# Make API calls
response = requests.get(f"{config['base_url']}/fhir/metadata", headers=headers)
```

#### For OAuth 2.0 Applications:
```python
import requests

# Get OAuth token
token_data = {
    'grant_type': 'client_credentials',
    'client_id': 'your-client-id',
    'client_secret': 'your-client-secret',
    'scope': 'system/CodeSystem.read system/ConceptMap.read'
}

response = requests.post('https://your-api.com/fhir/oauth/token', data=token_data)
token = response.json()['access_token']

# Use token for API calls
headers = {'Authorization': f'Bearer {token}'}
```

### Step 4: Security Best Practices

#### Key Rotation:
```bash
# Rotate JWT secret (every 90 days)
python -c "from key_generator import KeyGenerator; g = KeyGenerator(); print('New JWT Key:', g.generate_jwt_secret_key())"

# Rotate API keys (every 365 days)
python -c "from key_generator import KeyGenerator; g = KeyGenerator(); print('New API Key:', g.generate_api_key('client_name'))"
```

#### Monitoring:
```bash
# Check API key usage
curl -X GET "https://your-api.com/fhir/AuditEvent" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# Monitor failed authentication attempts
tail -f /var/log/fhir_api/app.log | grep "Security Event"
```

## 🔒 Security Features

### Authentication Methods:
1. **JWT Tokens**: For user sessions
2. **API Keys**: For system-to-system communication
3. **OAuth 2.0**: For third-party applications
4. **ABHA Tokens**: For patient data access

### Authorization:
- **Role-based access control** (RBAC)
- **Scope-based permissions**
- **Endpoint-level security**
- **Rate limiting**

### Audit Trail:
- **ISO 22600 compliant** logging
- **All authentication events** tracked
- **API usage monitoring**
- **Security incident detection**

## 🌐 API Endpoints by Permission

### Read-Only Access:
- `GET /fhir/metadata` - Capability statement
- `GET /fhir/CodeSystem/namaste` - NAMASTE codes
- `GET /fhir/ConceptMap/namaste-icd11` - Concept mappings
- `GET /fhir/ValueSet` - Value sets
- `GET /fhir/ValueSet/$expand` - Auto-complete search
- `GET /fhir/ValueSet/$lookup` - Concept details

### Write Access:
- `POST /fhir/Bundle` - Upload encounters
- `POST /fhir/ConceptMap/$translate` - Concept translation

### Admin Access:
- `GET /fhir/AuditEvent` - Audit logs
- `POST /fhir/oauth/token` - Token management

## 🚨 Security Alerts

### Common Issues:
1. **Weak JWT secrets** - Use 64+ character complex keys
2. **Exposed API keys** - Never log or share API keys
3. **Missing HTTPS** - Always use HTTPS in production
4. **No rate limiting** - Implement rate limiting for protection

### Emergency Procedures:
```bash
# Revoke all API keys
python -c "
import json
with open('keys/api_keys_registry.json', 'r') as f:
    keys = json.load(f)
for client in keys:
    keys[client]['expires_at'] = '2025-01-01T00:00:00'
with open('keys/api_keys_registry.json', 'w') as f:
    json.dump(keys, f, indent=2)
print('All API keys revoked')
"

# Generate new JWT secret
python -c "
import secrets, string
key = ''.join(secrets.choice(string.ascii_letters + string.digits + '!@#$%^&*') for _ in range(64))
print('New JWT Secret:', key)
"
```

## 📞 Support

For key management issues:
1. Check audit logs for suspicious activity
2. Rotate compromised keys immediately
3. Monitor API usage patterns
4. Contact security team for incidents

---

**⚠️ IMPORTANT**: Never commit `.env` files or private keys to version control. Use secure key management systems in production (AWS Secrets Manager, Azure Key Vault, etc.).
