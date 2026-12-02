# @openinc/parse-hooks

React Hooks for [Parse Server](https://parseplatform.org/), built on top of the [Parse JavaScript SDK](https://github.com/parse-community/Parse-SDK-JS).

- Fetch objects, lists, queries and Cloud Functions with a single hook
- Loading, error and reload handling built in
- Optional LiveQuery support for realtime updates
- Fully typed (TypeScript)
- Supports React 18 and React 19

## Installation

```sh
pnpm add @openinc/parse-hooks parse react
# or
npm install @openinc/parse-hooks parse react
```

`parse` (`^8.6.0`) and `react` (`^18.2.0 || ^19.0.0`) are peer dependencies.

> This package is published as an ES module only.

## Setup

Initialize the Parse SDK once, before any hook is used (e.g. in your app entry point):

```ts
import Parse from "parse";

Parse.initialize("YOUR_APP_ID");
Parse.serverURL = "https://example.com/parse";

// Only required if you use `live: true` with useParseQuery
Parse.liveQueryServerURL = "wss://example.com/parse";
```

For convenience, the `Parse` object is also re-exported:

```ts
import { Parse } from "@openinc/parse-hooks";
```

## Hooks

| Hook                                        | Purpose                                        |
| ------------------------------------------- | ---------------------------------------------- |
| [`useParseQuery`](#useparsequery)           | Run a `Parse.Query`, optionally with LiveQuery |
| [`useParseQueryFirst`](#useparsequeryfirst) | Get the first result of a `Parse.Query`        |
| [`useParseGet`](#useparseget)               | Get a single object by class and id            |
| [`useParseList`](#useparselist)             | List all objects of a class                    |
| [`useParseFunction`](#useparsefunction)     | Call a Cloud Function                          |
| [`useObjectState`](#useobjectstate)         | `useState` for objects with partial updates    |

All data hooks return an object of the following shape:

```ts
{
  result: ...;                // the fetched data (see each hook)
  loading: boolean;           // true while the first request is running
  error: Error | undefined;   // set if the request failed
  reload: () => void;         // run the request again
}
```

### ⚠️ Memoize your queries

Hooks that take a `Parse.Query` (or a class) re-run whenever the **reference** changes. Creating a new query on every render will cause an endless request loop. Always wrap queries in `useMemo`:

```tsx
// ❌ creates a new query on every render
const { result } = useParseQuery(new Parse.Query("Todo"));

// ✅ stable reference
const query = React.useMemo(() => new Parse.Query("Todo"), []);
const { result } = useParseQuery(query);
```

---

### useParseQuery

Runs a query and returns all matching objects.

```ts
function useParseQuery<T extends Parse.Object>(
  query: Parse.Query<T>,
  options?: {
    count?: boolean;
    live?: boolean;
    liveReload?: boolean;
    reloadThrottle?: number;
  }
): {
  result: T[];
  count: number;
  loading: boolean;
  error: Error | undefined;
  reload: () => void;
};
```

| Option           | Default | Description                                                                                                                         |
| ---------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `count`          | `false` | Additionally run `query.count()` and return the total in `count` (useful for pagination).                                           |
| `live`           | `false` | Subscribe to the query via LiveQuery. Created, updated, entered and left objects are merged into `result` automatically.            |
| `liveReload`     | `false` | With `live`, re-run the whole query on every LiveQuery event instead of merging the single object. Keeps sorting and limits intact. |
| `reloadThrottle` | –       | Minimum time in milliseconds between two reloads. Reloads triggered in between are combined into one.                               |

```tsx
import React from "react";
import { Parse, useParseQuery } from "@openinc/parse-hooks";

export function TodoList({ userId }: { userId: string }) {
  const query = React.useMemo(
    () =>
      new Parse.Query("Todo")
        .equalTo("owner", userId)
        .descending("createdAt")
        .limit(20),
    [userId]
  );

  const { result, count, loading, error, reload } = useParseQuery(query, {
    count: true,
    live: true,
    liveReload: true,
    reloadThrottle: 500,
  });

  if (loading) return <p>Loading…</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <>
      <p>
        Showing {result.length} of {count} todos
        <button onClick={() => reload()}>Reload</button>
      </p>
      <ul>
        {result.map((todo) => (
          <li key={todo.id}>{todo.get("title")}</li>
        ))}
      </ul>
    </>
  );
}
```

> **Note:** With `live: true` and without `liveReload`, new or updated objects are appended to the end of `result`. The order of the query is not preserved. Use `liveReload: true` if order or limits matter.

The LiveQuery subscription is closed automatically when the component unmounts or the query changes.

### useParseQueryFirst

Returns the first object matching a query (`query.first()`), or `undefined`.

```ts
function useParseQueryFirst<T extends Parse.Object>(
  query: Parse.Query<T>
): { result: T | undefined; loading; error; reload };
```

```tsx
const query = React.useMemo(
  () => new Parse.Query("Settings").equalTo("key", "theme"),
  []
);

const { result: setting } = useParseQueryFirst(query);
```

### useParseGet

Fetches a single object by its id (`query.get(id)`).

```ts
function useParseGet<T extends Parse.Object>(
  cls: new (...args: any[]) => T,
  id: string,
  options?: { includes?: string[] }
): { result: T | undefined; loading; error; reload };
```

| Option     | Description                                       |
| ---------- | ------------------------------------------------- |
| `includes` | Pointer fields to include (`query.include(...)`). |

```tsx
const Todo = Parse.Object.extend("Todo");

const {
  result: todo,
  loading,
  error,
} = useParseGet(Todo, todoId, {
  includes: ["owner"],
});
```

The request runs again when `cls` or `id` changes. If `id` is empty, no request is sent.

### useParseList

Lists all objects of a class, sorted by `updatedAt` (newest first).

```ts
function useParseList<T extends Parse.Object>(
  cls: new (...args: any[]) => T,
  options?: { count?: boolean; includes?: string[] }
): { result: T[]; count: number; loading; error; reload };
```

| Option     | Description                                       |
| ---------- | ------------------------------------------------- |
| `count`    | Additionally return the total number in `count`.  |
| `includes` | Pointer fields to include (`query.include(...)`). |

```tsx
const Todo = Parse.Object.extend("Todo");

const { result: todos, count } = useParseList(Todo, { count: true });
```

> **Note:** The Parse Server default limit applies (100 objects). Use `useParseQuery` with a custom query if you need filtering, sorting or pagination.

### useParseFunction

Calls a Cloud Function via `Parse.Cloud.run(name, params)`.

```ts
function useParseFunction<T>(
  name: string,
  params: any,
  dependency?: any
): { result: T | undefined; loading; error; reload };
```

The function is called again when `name` or `dependency` changes. **Changes to `params` alone do not trigger a new call.** Pass a value (e.g. a primitive or a memoized object) as `dependency` to control when the function runs again:

```tsx
const { result: stats, loading } = useParseFunction<{ total: number }>(
  "getStats",
  { from, to },
  `${from}-${to}`
);
```

### useObjectState

A small helper like `useState`, but for objects. The setter merges partial updates, and a reset function restores the initial state.

```ts
function useObjectState<T>(
  initialState: T
): [state: T, set: (value: Partial<T>) => void, reset: () => void];
```

```tsx
const [form, setForm, resetForm] = useObjectState({
  title: "",
  done: false,
});

<input
  value={form.title}
  onChange={(e) => setForm({ title: e.target.value })}
/>
<button onClick={resetForm}>Reset</button>
```

## TypeScript

All hooks are generic. If you use typed Parse subclasses, the result is typed accordingly:

```ts
class Todo extends Parse.Object<{ title: string; done: boolean }> {
  constructor() {
    super("Todo");
  }
}
Parse.Object.registerSubclass("Todo", Todo);

const query = React.useMemo(() => new Parse.Query(Todo), []);
const { result } = useParseQuery(query); // result: Todo[]
```

## Development

```sh
pnpm install
pnpm run build   # compile to dist/
pnpm start       # compile in watch mode
```

Releases are published automatically to npm by [semantic-release](https://github.com/semantic-release/semantic-release) when changes are pushed to `master`. Use [Conventional Commits](https://www.conventionalcommits.org/) (`fix:`, `feat:`, …) to control the next version.

## License

MIT © [open.INC GmbH](https://openinc.de)
