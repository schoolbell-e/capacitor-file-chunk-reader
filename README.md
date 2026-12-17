> [!CAUTION]
> ## 이 저장소는 더 이상 사용하지 않습니다 (2026-12-17 archive)
>
> 이 플러그인은 **[sbe-workspace의 `libs/capacitor-file-chunk-reader`](https://github.com/schoolbell-e/sbe-workspace/tree/main/libs/capacitor-file-chunk-reader)** 로 이관됐습니다.
>
> - 기능 추가·버그 수정·PR은 모두 `sbe-workspace`(base `main`)에서 진행합니다.
> - 앱은 `sbe-workspace` 안의 코드를 씁니다. 이 저장소를 고쳐도 앱에 반영되지 않습니다.
> - 이 저장소는 과거 이력 확인과 옛 버전 설치용으로만 남겨 둡니다.

# capacitor-file-chunk-reader

can read only a part of a file

## Install

```bash
npm install capacitor-file-chunk-reader
npx cap sync
```

## API

<docgen-index>

* [`readFileChunk(...)`](#readfilechunk)
* [`readFileSize(...)`](#readfilesize)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### readFileChunk(...)

```typescript
readFileChunk(params: ReadFileChunkParams) => Promise<{ data: string; }>
```

| Param        | Type                                                                |
| ------------ | ------------------------------------------------------------------- |
| **`params`** | <code><a href="#readfilechunkparams">ReadFileChunkParams</a></code> |

**Returns:** <code>Promise&lt;{ data: string; }&gt;</code>

--------------------


### readFileSize(...)

```typescript
readFileSize(params: { path: string; }) => Promise<{ size: number; }>
```

| Param        | Type                           |
| ------------ | ------------------------------ |
| **`params`** | <code>{ path: string; }</code> |

**Returns:** <code>Promise&lt;{ size: number; }&gt;</code>

--------------------


### Interfaces


#### ReadFileChunkParams

| Prop        | Type                |
| ----------- | ------------------- |
| **`path`**  | <code>string</code> |
| **`start`** | <code>number</code> |
| **`end`**   | <code>number</code> |

</docgen-api>
