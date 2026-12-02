# Postman: C2B Hakikisha service

Requests for every endpoint of the C2B Hakikisha service, and the environment that goes with them.

| File | What it is |
|---|---|
| `Premisave_C2B_Hakikisha_Service.postman_collection.json` | The requests of the C2B Hakikisha service |
| `Premisave_C2B_Hakikisha_Local.postman_environment.json` | Its local environment |
| `premisave-backend.postman_collection.json` | Every service in one collection, including the wallet commercial API |
| `premisave-local.postman_environment.json` | The environment of that collection |

## Use

1. In Postman choose Import and select the collection and its environment.
2. Select the **Premisave C2B Hakikisha Local** environment. `base_url_c2b_hakikisha` is `http://localhost:8090`: change it if your port differs.
3. Fill in `email` and `password` and run **00 Sign in > Sign in (email and password)**. The script saves `token`; every request uses it.
   The accounts live in the auth service, so `base_url` must point at it (default `http://localhost:8080`).
4. Admin and staff requests use `admin_token`, `finance_token`, `operations_token` or `support_token`. Run **Sign in by role** first.

Ids that a request needs, such as `listing_id`, are collection variables: paste the id from an earlier answer once and every request that uses it picks it up.
Secrets (passwords, tokens, keys) are marked secret in the environment. Do not share an environment file that has them filled in.

## Keeping it up to date

Run this in the AI service repository, with all the service repositories next to it:

```
python3 tool/postman_sync.py            # shows what is missing
python3 tool/postman_sync.py --write    # adds a request for every endpoint that has none
```

Requests that exist are never changed. Add `--prune` to also remove requests whose endpoint no longer exists.
