# Private Reddit cache in S3

This stack manages the legacy Reddit archive. Workers Bridge MCP handles current Reddit reads. [Archived collector and recovery workflow](https://github.com/yuitof/encyclopedic_knowledge_of_english_language/blob/6a65db066019238c6b25021437e3a234df7f9a66/docs/reddit.md)

This optional stack creates a separate encrypted, versioned bucket in **us-west-1**, with public access blocked, TLS required and retained data on stack deletion. It does not deploy a collector, collect account data, change the bridge or connect to the website build.

```bash
bash infra/reddit-cache/deploy.sh
```

Deployment requires the user's AWS deployment authorization. The script saves noncredential outputs only to ignored `.codex/tmp/reddit/s3-config.json`. The stack was deployed on 2026-11-18. A local conditional manifest write and read passed, and a subsequent authorized local Chrome workflow uploaded validated source snapshots. Account membership, exact source counts and validation evidence remain private.

`CacheAccessPolicyArn` grants only `s3:GetObject`/`s3:PutObject` under:

```text
cache/reddit/v1/accounts/*/index.json
cache/reddit/v1/accounts/*/posts/*
```

There is no bucket listing, delete, credential storage or whole-directory sync. Indexes are compressed JSON. Sources use immutable SHA-256 keys, validated content and digest checks. The collector uploads sources before conditionally merging the remote manifest; local progress survives a failed upload. Cookies, session files, raw HTML and runtime dependencies never sync.

Attach this managed policy to the existing scoped runtime role through the optional `RedditCacheAccessPolicyArn` parameter in [the shared role template](../cloud-runtime/template.yaml). Existing YouTube/X policies and bridge grants remain separate. The optional standalone OIDC role requires exact issuer/audience/subject bindings like the X cache stack; it has no bridge permissions by itself. Save/apply the Cloud connection and verify its STS identity before claiming it uses an updated role.

The archived collector used `REDDIT_CACHE_BUCKET` and `REDDIT_ACCOUNT` (the lowercase username) for storage. Use a scoped AWS OIDC identity for Cloud archive access and preserve the ordinary S3 proxy and CA settings.

Deployment status on 2026-11-18: the bucket stack is CREATE_COMPLETE and the Reddit policy is attached through the UPDATE_COMPLETE shared-runtime stack. The measured Cloud STS role was `english-vault-cloud-runtime`; local empty validation-manifest write/read passed. At that initial acceptance, Cloud S3 I/O and real-source durability were untested because the Cloud task hit its usage limit and local bridge requests returned HTTP 403. No account archive was uploaded during that initial check. The later local Chrome acceptance below establishes real-source persistence; Cloud I/O remains untested. Cookies and raw pages are never uploaded.

The later local Chrome fix verified signed-in HTML, source parsing and content-addressed source uploads using the existing authorized session. Browser profiles, raw page diagnostics and all authentication data remain local and outside the S3 upload allowlist. Cloud route/storage testing remains separate.

The subsequent real Cloud S3 test used the active `english-vault-cloud-runtime` role and attempted only the isolated empty validation manifest. It failed with proxy CONNECT HTTP 403 before AWS responded. The exact bucket regional hostname (`${REDDIT_CACHE_BUCKET}.s3.us-west-1.amazonaws.com`) was absent from both startup and live network rules. Add that single hostname to the Cloud network allowlist, preserving existing grants, before a fresh S3 validation. This is distinct from IAM AccessDenied; no credentials, role grants or Reddit session were changed and no Cloud S3 roundtrip is claimed.
