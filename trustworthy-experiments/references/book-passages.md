# Trustworthy Online Controlled Experiments

**Author:** Ron Kohavi, Diane Tang, and Ya Xu

**Material note:** Full-book extraction. These are teaching passages copied from the book; prefer them over memory.

Teaching passages only: definitions, principles, and frameworks copied from the book extract.
No copyright pages, publisher blocks, ISBN/LOC, tables of contents, index entries, praise, forewords, or author bios.
Quote from these when coaching. If a topic is not here, say it is not covered in this material.

---

## Overall Evaluation Criterion (OEC)

*Section in book:* Overall Evaluation Criterion (OEC)

A quantitative measure of the experiment's objective. For example, your OEC might be active days per user, indicating the number of days during the experiment that users were active (i.e., they visited and took some action). Increasing this OEC implies that users are visiting your site more often, which is a great outcome. The OEC must be measurable in the short term (the duration of an experiment) yet believed to causally drive long-term strategic objectives. In the case of a search engine, the OEC can be a combination of usage (e.g., sessions-per-user), relevance (e.g., successful sessions, time to success), and advertisement revenue (not all search engines use all of these metrics or only these metrics).

---

## Guardrails

Guardrail metrics guard against violated assumptions and come in two types: metrics that protect the business and metrics that assess the trustworthiness and internal validity of experiment results. Here, we focus on the first type of organizational guardrails, while trustworthiness guardrail metrics are discussed in Chapter 21. While our eyes are usually on the goal and driver metrics, guardrail metrics are important to ensure we move towards success with the right balance and without violating important constraints. For example, our goal may be to get as many users as possible to register, but we don't want the per-user engagement level to drop drastically.

---

## Sample Ratio Mismatch (SRM)

*Section in book:* Sample Ratio Mismatch (SRM)

If the ratio of users (or any randomization unit) between the variants is not close to the designed ratio, the experiment suffers from a Sample Ratio Mismatch (SRM). For example, if the experiment design is for a ratio of one-to-one (equally sized Control and Treatment), then deviations in the actual ratio of users in an experiment likely indicate a problem that requires debugging. With large numbers, a ratio smaller than 0.99 or larger than 1.01 for a design that called for 1.0 more than likely indicates a serious issue. The experimentation system should generate a strong warning and hide any scorecards and reports, if the p-value for the ratio is low (e.g., below 0.001).

---

## Twyman's law

Twyman's Law: "Any figure that looks interesting or different is usually wrong."

When we see a surprisingly positive result, such as a significant improvement to a key metric, the inclination is to build a story around it, share it, and celebrate. When the result is surprisingly negative, the inclination is to find some limitation of the study or a minor flaw and dismiss it.

Experience tells us that many extreme results are more likely to be the result of an error in instrumentation (e.g., logging), loss of data (or duplication of data), or a computational error.

---

## Trustworthiness of results

*Section in book:* Threats to Internal Validity

Internal validity refers to the correctness of the experimental results without attempting to generalize to other populations or time periods. Here are some common threats:

Violations of SUTVA. In the analysis of controlled experiments, it is common to apply the Stable Unit Treatment Value Assumption (SUTVA), which states that experiment units (e.g., users) do not interfere with one another. Their behavior is impacted by their own variant assignment, and not by the assignment of others.

---

## Peeking / early stopping care

*Section in book:* Peeking at p-values

When running an online controlled experiment, you could continuously monitor the p-values. In fact, early versions of the commercial product Optimizely encouraged this. Such multiple hypothesis testing results in significant bias (by 5-10x) in declaring results to be statistically significant. Here are two alternatives: 1. Use sequential tests with always valid p-values, or a Bayesian testing framework. 2. Use a predetermined experiment duration, such as a week, for determining statistical significance.

---

## Scientific method / controlled experiments

*Section in book:* Online Controlled Experiments Terminology

In the most common online controlled experiments, users are randomly split between variants in a persistent manner (a user receives the same variant in multiple visits). In our opening example from Bing, the Control was the original display of ads and the Treatment was the display of ads with longer titles. The users' interactions with the Bing web site were instrumented, that is, monitored and logged. From the logged data, metrics are computed, which allowed us to assess the difference between the variants for each metric.

---
