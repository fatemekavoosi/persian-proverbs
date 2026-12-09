# Persian Proverbs Benchmark

(work in progress)

## Research question
Do open language models understand the real meaning of persian proverbs or do they rely on the literal meaning of words?

## Motivation
Persian language is one of the most poetic and beautiful languages that exists and proverbs are one of the most fascinating things in human language especially in persian!
For example,"قطره قطره جمع گردد وانگهی دریا شود" is not about water. A model that only reads the surface of the text will misunderstood this.Persian is also less represented than English in
training data, so this is a good test for low-resource figurative understanding.

## Method
Each item is a multiple-choice question with four options:
- the correct figurative meaning
- the literal meaning (a "trap" option)
- a plausible but wrong meaning
- an unrelated meaning
 the model sees the proverb and the options and must choose one of the options.
 All meanings and options are written by hand.

## Metrics
- **Accuracy**: how often the model chooses the correct meaning.
- **Literal trap rate**: among wrong answers, how often the model chooses the literal option.

## فارسی
آیا مدل های زبانی باز معنای واقعی ضرب المثل های فارسی را میفهمند یا فقط بر اساس معنای لفظی و ظاهری کلمات پاسخ می دهند؟
