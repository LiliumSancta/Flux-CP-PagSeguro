## 2024-10-25 - Hardcoded Secrets in Configuration Files

**Vulnerability:** Found placeholders for sensitive credentials (PagSeguro API keys, emails) in a committed PHP configuration file (`addons/pagseguro/config/addon.php`). This pattern encourages users to edit the file directly and commit secrets to the repository, leading to credential leakage.

**Learning:** Configuration files that return associative arrays are convenient for FluxCP addons but can easily become a trap for hardcoding secrets if they don't explicitly support or encourage environment variables. The codebase lacked mechanisms to load these from a secure environment.

**Prevention:** Use `getenv()` for any sensitive value in configuration files. Provide fallbacks only if necessary for non-sensitive defaults. Ensure documentation instructs users to set environment variables instead of modifying the code.
