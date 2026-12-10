# How we deploy

!!! warning
    Do not deploy on Fridays after 3pm unless it is a rollback.

## Steps

=== "Staging"

    ```bash
    ./deploy.sh --env staging
    ```

=== "Production"

    ```bash
    ./deploy.sh --env production --confirm
    ```

!!! danger "Production"
    A production deploy cannot be undone from the script. Use a rollback.

??? info "Why the confirm flag?"
    This collapsible block is closed by default. The flag forces a second look
    before anything reaches customers.

???+ example "Open by default"
    A collapsible block that starts expanded.
