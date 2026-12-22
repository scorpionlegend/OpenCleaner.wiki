# Safety & Security

Safety is the highest priority of OpenCleaner.

## Safety Principles

1. **Never delete without explicit approval** - deletions only through the cleaning API after approval; dry-run by default
2. **Separate detection from deletion** - three phases: detect, approve, delete
3. **Isolate platform-specific code** - system-directory guards and permission checks live in `platform`
4. **Validate permissions** - read for analysis, write for deletion; failures are reported, not forced
5. **Handle symbolic links** - tracked to prevent loops; cleaning stops at filesystem boundaries
6. **Recover from errors** - failed deletions are logged and reported; remaining items continue

## Security Considerations

- **Plugins are not sandboxed** - in-process native code; load only trusted plugins, verify API version
- **Filesystem safety** - never flag on extension alone; canonicalize paths; isolate tests in temp dirs
- **Safe defaults** - dry-run and approval on by default; exclusion lists supported
- **Input validation** - validate paths, handle empty/missing paths without panics
- **Testing safety** - never run destructive tests against real system directories; use isolated temp environments

## Pre-Operation Checklist

- [ ] Platform detected and configured
- [ ] Target directories validated (not system directories)
- [ ] Approval obtained (unless dry-run)
- [ ] Permissions verified
- [ ] Symbolic links handled
- [ ] Filesystem boundaries respected
- [ ] Exclusion rules applied
- [ ] Dry-run confirmed when testing
- [ ] Error recovery verified
- [ ] Report generation enabled
