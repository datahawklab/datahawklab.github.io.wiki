```
get_vault_token() {
    local VAULT_ADDR=$1        # Vault server URL (e.g., http://127.0.0.1:8200)
    local LOGIN_PATH=$2        # Login endpoint (e.g., /v1/auth/userpass/login/<username>)
    local PAYLOAD=$3           # JSON payload for login (e.g., '{"password": "mypassword"}')

    # Make a POST request to the Vault login endpoint
    local RESPONSE=$(curl -s --request POST \
        --header "Content-Type: application/json" \
        --data "$PAYLOAD" \
        "$VAULT_ADDR$LOGIN_PATH")

    # Check if the response contains an error
    if echo "$RESPONSE" | grep -q '"errors"'; then
        echo "Error logging into Vault: $(echo "$RESPONSE" | grep -o '"errors":[^}]*' | sed -E 's/"errors":\[|"|\]//g')"
        return 1
    fi

    # Extract and return the token from the response
    local TOKEN=$(echo "$RESPONSE" | grep -o '"client_token":"[^"]*' | sed -E 's/"client_token":"//')
    if [ -n "$TOKEN" ]; then
        echo "$TOKEN"
    else
        echo "Failed to retrieve token from response"
        return 1
    fi
}```


```
VAULT_ADDR="http://127.0.0.1:8200"
LOGIN_PATH="/v1/auth/userpass/login/my-username"
PAYLOAD='{"password": "my-password"}'

TOKEN=$(get_vault_token "$VAULT_ADDR" "$LOGIN_PATH" "$PAYLOAD")

if [ $? -eq 0 ]; then
    echo "Vault Token: $TOKEN"
else
    echo "Failed to retrieve Vault token."
fi
```

```
VAULT_ADDR="http://127.0.0.1:8200"
LOGIN_PATH="/v1/auth/approle/login"
PAYLOAD='{"role_id": "my-role-id", "secret_id": "my-secret-id"}'

TOKEN=$(get_vault_token "$VAULT_ADDR" "$LOGIN_PATH" "$PAYLOAD")

if [ $? -eq 0 ]; then
    echo "Vault Token: $TOKEN"
else
    echo "Failed to retrieve Vault token."
fi
```