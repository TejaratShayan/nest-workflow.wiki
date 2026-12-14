# Development

```bash
npm ci --legacy-peer-deps --ignore-scripts
npm run type-check
npm test
npm run build
npm pack
```

See [source contracts](https://github.com/TejaratShayan/nest-workflow/blob/main/src/domain/types.ts), [ports](https://github.com/TejaratShayan/nest-workflow/blob/main/src/domain/ports.ts) and [tests](https://github.com/TejaratShayan/nest-workflow/tree/main/test/). MIT [LICENSE](https://github.com/TejaratShayan/nest-workflow/blob/main/LICENSE). CI and npm publication are separate workflows; configure npm Trusted Publishing before invoking publish.yml.

---
[Home](https://github.com/TejaratShayan/nest-workflow/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-workflow/wiki/API-Index)
