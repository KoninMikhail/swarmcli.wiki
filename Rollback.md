# Rollback

How to revert to a previous version when issues occur.

## Quick Rollback

```bash
swarmcli rollback my-app
```

Rolls back to the previous successful deployment.

## Rollback to Specific Version

```bash
swarmcli rollback my-app --to-version 2   # 2 versions back
swarmcli rollback my-app --to-version 5   # 5 versions back
```

## Dry-run Rollback

Preview without execution:

```bash
swarmcli rollback my-app --dry-run
```

```
Would rollback to:
  Timestamp: 2024-12-21T10:00:00Z
  Services:
    - api: server-dev-abc1234 (commit: abc1234)
    - worker: server-dev-abc1234 (commit: abc1234)
```

## How Rollback Works

1. Read deploy history from `stacks/<stack>/.deploy/history.jsonl`
2. Find previous successful deployment
3. Check if images still exist locally
4. If images missing — rebuild from saved commit SHAs
5. Re-deploy with previous configuration and image tags
6. Save rollback as new history entry

## Deploy History

SwarmCLI stores history inside each stack in `.deploy/`:

```bash
cat profiles/server-dev/stacks/my-app/.deploy/history.jsonl
```

History is pruned to keep the last `keep_images_count` records.

## When to Use Rollback

**Use rollback:**
- Service doesn't start after deploy
- Critical bug in new version
- Need to quickly return to working state

**Don't use rollback:**
- Configuration issue — fix config and redeploy
- DB schema changed — migrations are irreversible
- Need specific version — use `--branch` instead

## Image Retention

Rollback only works if images are retained on the server.

```yaml
# config.yaml
swarm:
  keep_images_count: 5
```

If an image was removed, SwarmCLI rebuilds from the saved commit:

```
✗ image not found: local/api:server-dev-abc1234
  rebuilding from commit abc1234...
✓ successfully rebuilt
```

## Rollback Alternatives

### Docker Service Rollback

```bash
docker service rollback my-app_api
```

Rolls back to previous Docker service spec (not SwarmCLI version).

### Deploy Old Branch

```bash
swarmcli deploy my-app --branch v1.2.3
```

## Troubleshooting

| Error | Solution |
|-------|---------|
| "no deploy history found" | No previous deploys recorded. Deploy with SwarmCLI first. |
| "commit not found" | Commit removed from repo. Try `--to-version 2` |
| "image rebuild failed" | Old code doesn't build. Try a different version. |

## Best Practices

1. **Keep enough versions** — set `keep_images_count: 5` minimum
2. **Don't delete history** — `.deploy/` folders are the foundation for rollback
3. **Test rollback on dev** — `swarmcli rollback my-app --dry-run`
4. **Monitor after rollback** — `swarmcli ps my-app && swarmcli logs my-app --service api`

---

See also: [[Deploy-Flow]], [[Deployment-Guide]], [[CLI-Reference]]
