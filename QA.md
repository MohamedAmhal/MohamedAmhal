[← Mohamed Amhal](./README.md)

![Pyrite](./assets/view3.png)

## The test passed. Did the app work?

A driver starts with stops **A, B, C**. Dispatch cancels **B**. The app now lists **A, B**.

```ts
expect(activeStops).toHaveLength(2);
```

<details>
<summary>Ship it</summary>

Count again by identity. B is still visible and C has vanished. The assertion passed because it only checked the length.

</details>

<details>
<summary>Block the release</summary>

Exactly. The driver could miss stop C. Compare the remaining IDs, ignoring display order if order is irrelevant.

```ts
expect([...activeStops].sort()).toEqual(["A", "C"]);
```

</details>

### How I’d test the test

For PYRITE, my experiment is to deliberately remove the wrong stop. If a generated test stays green after that mutation, it needs a stronger assertion.

---

<a href="./AI.md"><img width="32%" src="./assets/tab1.png" alt="AI"></a> <a href="./Data.md"><img width="32%" src="./assets/tab2.png" alt="Data"></a> <a href="./QA.md"><img width="32%" src="./assets/tab3.png" alt="QA"></a>
