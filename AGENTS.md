# Guide for agents

This repo is one complete SML model (~9k tokens) with each common construct once.

1. Load every file before writing SML. Comments in the YAML mark rules the YAML does not show, and mistakes that `sml-cli validate` does not catch.
2. Check property names and allowed values in the spec: [sml-reference](https://github.com/semanticdatalayer/SML/tree/main/sml-reference). If this model and the spec disagree, follow the spec.
3. For less common features, use [sml-models-tutorials-example-full](https://github.com/semanticdatalayer/sml-models-tutorials-example-full): find the feature in its `README.md` index and open only that file.
4. Run `sml-cli validate <folder>` on your model. A clean result does not prove that it deploys or returns correct numbers.
