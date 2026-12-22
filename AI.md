[← Mohamed Amhal](./README.md)

![SoulFlame](./assets/view1.png)

## Which token gets the biggest boost?

Imagine that SoulFlame, my language model project, gives three possible next tokens the scores **3, 2 and 1**. I lower the temperature from 1 to 0.5 before sampling. Which token gains probability?

<details>
<summary>The token with score 3</summary>

Exactly. Its probability rises from **66.5% to 86.7%**. Dividing the scores by 0.5 doubles the gaps before softmax.

</details>

<details>
<summary>All three equally</summary>

The probabilities must still sum to one. The distribution changes from roughly **67 / 24 / 9** to **87 / 12 / 1**. The highest score gains at the expense of the others.

</details>

### Inside Hephaestus

My personal AI lab connects four questions. **SoulFlame** explores how to train a transformer in PyTorch. **CUPELLUM** explores how to compare its outputs. **PYRITE** tests whether generated checks catch defects. **FORGE** explores when an agent should ask a human to review its work.

[Explore my ML implementations](https://github.com/MohamedAmhal/Maching_learning_models_from_scratch)

---

<a href="./AI.md"><img width="32%" src="./assets/tab1.png" alt="AI"></a> <a href="./Data.md"><img width="32%" src="./assets/tab2.png" alt="Data"></a> <a href="./QA.md"><img width="32%" src="./assets/tab3.png" alt="QA"></a>
