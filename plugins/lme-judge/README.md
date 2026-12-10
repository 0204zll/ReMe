# ReMe LongMemEval Judge

Trusted LongMemEval scoring plugin. Install it alongside `plugins/lme` for a full benchmark run. Meta-ReMe candidate bundles must not include this plugin.

Unrecognized yes/no output is retried once. If both outputs are invalid, the Job fails instead of returning a score.

The standalone runner and HoMe pass the dataset's `question_id` to `answer_judge`. For IDs containing `_abs`,
the judge checks whether the response recognizes that the conversation lacks the requested information. Other IDs
and calls that omit `question_id` use the usual rubric for `question_type`. This follows the
[LongMemEval reference evaluator](https://github.com/xiaowu0162/LongMemEval/blob/main/src/evaluation/evaluate_qa.py).
