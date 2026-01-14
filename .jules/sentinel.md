## 2024-05-22 - Configuration Management via Environment Variables
**Vulnerability:** Hardcoded secrets (API keys, Tokens) pattern in configuration files.
**Learning:** The project used PHP files returning arrays for configuration, encouraging users to hardcode secrets directly in the file.
**Prevention:** Modified configuration files to use `getenv('VAR_NAME') ?: 'default'` to allow injecting secrets via environment variables while maintaining backward compatibility. This aligns with 12-Factor App principles.
