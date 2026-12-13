# Week 01 — Prompt Engineering Portfolio

**Repository:** `sharafai-ai-track`  
**Folder:** `week-01`  
**File:** `prompts.md`

> **ملاحظة حول الدقة:** تم تحليل ملفات التمارين المرفقة والتحقق من المخرجات الحسابية والاختبارات الممكنة. تم الآن تشغيل الأوامر المحسّنة الخاصة بالشبكات العصبية وOverfitting وTensorFlow/Keras على Claude، وأُضيف تقييم الردود التي أرسلتها المستخدم. لم يتم تشغيل الأوامر الضعيفة على Claude، لذلك ملخصاتها تشرح محدودية صياغتها ولا تمثل نتائج تجربة فعلية.

---

## Prompt 1 — Refactor Employee Salaries with OOP
**Source:** Lab Exercise 1 — `ex1_oop_salaries.py`

### Weak Prompt
```text
Convert this code to OOP.
```

### Weak Response Summary
لم يتم تشغيل هذا الأمر الضعيف فعلياً على Claude؛ الملخص التالي يصف النقص المتوقع من صياغته فقط. الطلب لا يحدد شكل التصميم المطلوب أو قواعد حساب الرواتب أو مبادئ OOP الواجب تطبيقها. لذلك قد ينتج عنه تحويل شكلي إلى class واحدة، من دون ضمان استخدام Abstract Class أو الوراثة أو تعدد الأشكال، ومن دون التحقق من الرواتب.

### Improved Prompt (T-C-R-E-I)
```text
You are a senior Python software engineer and code reviewer.

Task:
Refactor the employee salary code below into a clean object-oriented design.

Context:
- Follow the Single Responsibility Principle (SRP).
- Create an abstract base class named Employee.
- Define an abstract method named calculate_salary().
- Implement FullTimeEmployee and PartTimeEmployee as subclasses.
- FullTimeEmployee salary = hours * 25 + 500.
- PartTimeEmployee salary = hours * 20.
- Demonstrate inheritance and polymorphism.
- Make it easy to add another employee type without changing the existing employee subclasses.
- Use clear names, type hints, and readable Python code.

Reference input:
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

Evaluate:
Check that Employee is abstract and both subclasses override calculate_salary().
Verify every salary calculation using the supplied data.

Output:
1. Complete refactored Python code.
2. A short explanation of the class design and OOP principles.
3. The expected salary output for all three employees.
```

### Improved Response Summary
الحل الصحيح ينشئ `Employee` كصنف مجرد (Abstract Base Class) باستخدام `ABC` و`abstractmethod`، ويعرّف `calculate_salary()` كدالة مجردة. يرث منه `FullTimeEmployee` و`PartTimeEmployee`، ويعيد كل صنف تعريف الدالة لحساب راتبه وفق نوعه. عند المرور على قائمة من كائنات `Employee` واستدعاء `calculate_salary()` دون فحص نوع كل موظف، يظهر تعدد الأشكال (Polymorphism).

**الرواتب المتحقّق منها من بيانات التمرين:**
- Ahmad: `160 * 25 + 500 = 4500`
- Sarah: `80 * 20 = 1600`
- Omar: `150 * 25 + 500 = 4250`

### Evaluation → Iteration
- **Evaluation:** التصميم يحقق التجريد والوراثة وتعدد الأشكال إذا كانت `Employee` مجردة، وكل صنف فرعي ينفذ `calculate_salary()`. الأرقام الصحيحة هي 4500 و1600 و4250.
- **Iteration:** لتحسين قابلية التوسع، أضيف إلى الطلب: “Use a list of Employee objects and calculate salaries through polymorphism without checking each employee type in the main loop. Include a small test for each subclass.”
- **Why better:** الطلب المحسّن يحدد البنية المطلوبة، قواعد الحساب، بيانات الاختبار، وشكل المخرجات؛ لذلك يسهل فحص صحة الحل بدلاً من الاكتفاء بتحويل عام إلى OOP.

---

## Prompt 2 — Optimize Two Sum from O(N²) to O(N)
**Source:** Lab Exercise 4 — `ex4_two_sum.py`

### Weak Prompt
```text
Make this function faster.
```

### Weak Response Summary
لم يتم تشغيل هذا الأمر الضعيف فعلياً على Claude؛ الملخص التالي يصف النقص المتوقع من صياغته فقط. الطلب لا يحدد التعقيد المستهدف ولا الحالات التي يجب التعامل معها. قد يقترح تحسينات عامة، لكنه لا يضمن إزالة الحلقة المتداخلة أو الحفاظ على سلوك الدالة عند عدم وجود حل.

### Improved Prompt (T-C-R-E-I)
```text
You are an experienced Python algorithm engineer.

Task:
Optimize the following Two Sum function from O(N^2) to average O(N) time.

Context:
- Use a dictionary (hash map) to store previously seen numbers and their indices.
- Return the indices of two different elements whose values add up to target.
- Return None when no valid pair exists.
- Do not use the same array element twice.
- Handle empty input, negative numbers, duplicate values, and no-solution cases.
- Target average time complexity O(N) and extra space complexity O(N).

Reference code:
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

Evaluate:
Explain why the new approach is O(N) average time and verify the edge cases.

Output:
1. Complete Python function.
2. A short explanation of the dictionary lookup.
3. A table comparing time and space complexity before and after.
4. At least four assert tests, including duplicates and negative numbers.
```

### Improved Response Summary
الحل المناسب يستخدم قاموساً لتخزين الأعداد التي مرّ عليها مع فهارسها. عند كل عنصر يحسب `target - num`، ويتحقق هل العدد المكمل موجود مسبقاً. إذا وُجد يعيد الفهرسين، وإلا يخزّن العدد الحالي ويتابع. بهذه الطريقة لا يحتاج إلى حلقتين متداخلتين.

**تنفيذ مرجعي واختبارات:**
```python
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return None

assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([3, 3], 6) == [0, 1]
assert two_sum([-3, 4, 3, 90], 0) == [0, 2]
assert two_sum([], 5) is None
assert two_sum([1, 2, 3], 7) is None
```

### Evaluation → Iteration
- **Evaluation:** يمر الحل على القائمة مرة واحدة، ويستخدم عمليات بحث وإدخال في القاموس بمتوسط زمن `O(1)`؛ لذلك الزمن المتوسط `O(N)` والمساحة الإضافية `O(N)`. الحل يعيد `None` إذا لم يجد زوجاً.
- **Iteration:** أضيف إلى الطلب: “Explain why the current number is checked against the dictionary before it is inserted, and include a test proving that one element cannot be used twice.”
- **Why better:** يحدد الطلب التعقيد المطلوب والحالات الطرفية وشكل الاختبارات، كما يمنع خطأ استخدام العنصر نفسه مرتين.

| Approach | Time complexity | Extra space |
|---|---:|---:|
| Original nested loops | O(N²) | O(1) |
| Dictionary / Hash Map | O(N) average | O(N) |

---

## Prompt 3 — Compare AI Models on a Machine Learning Explanation
**Source:** Weekly Task — Model comparison

### Weak Prompt
```text
Explain neural networks.
```

### Weak Response Summary
هذا الطلب واسع جداً؛ لا يحدد مستوى المتعلم أو اللغة أو الجزء المطلوب من الشبكات العصبية. قد يحصل المستخدم على شرح عام يتضمن مفاهيم كثيرة دفعة واحدة، من دون ترتيب مناسب أو مثال يوضح آلية التنبؤ.

### Improved Prompt (T-C-R-E-I)
```text
Act as a patient Machine Learning instructor teaching a software engineering student.

Task:
Explain how a basic neural network makes a prediction (forward propagation).

Context:
- The learner knows basic Python and has started studying Machine Learning.
- Explain in simple Arabic, while keeping important technical terms in English.
- Explain the role of neurons, weights, bias, and activation functions.
- Use one small, intuitive example.
- Do not introduce backpropagation until the forward pass is clear.

References:
Use standard introductory neural-network terminology.

Evaluate:
The explanation must be technically correct, beginner-friendly, logically ordered, and distinguish the input layer, hidden layer, and output layer.

Output:
1. A step-by-step explanation.
2. A small text-based flow: Inputs → Hidden Layer → Output.
3. A glossary of key English terms with Arabic meanings.
4. One short check-for-understanding question.
```

### Improved Response Summary
الشرح الجيد يوضح أن البيانات تدخل إلى **Input Layer**، ثم تُضرب القيم بالأوزان **Weights** وتُضاف إليها الانحيازات **Biases**. تنتج القيم من كل طبقة وتُمرّر عبر **Activation Function** عند الحاجة، ثم تصل إلى **Output Layer** لإنتاج التنبؤ. هذا المرور من المدخلات إلى المخرجات يسمى **Forward Propagation**.

**مصطلحات أساسية:**
- Neuron: عصبون/وحدة حسابية.
- Weight: وزن يحدد تأثير المدخل.
- Bias: انحياز يضاف إلى المجموع.
- Activation Function: دالة تنشيط تضيف لاخطية إلى النموذج.
- Forward Propagation: الانتشار الأمامي لإنتاج التنبؤ.

### Evaluation → Iteration
- **Evaluation:** الطلب المحسّن يحدد بوضوح أن المطلوب هو التنبؤ عبر Forward Propagation، ويحدد مستوى الشرح واللغة والمفاهيم والمخرجات. يجب التأكد من أن الرد لا يخلط بين Forward Propagation وBackpropagation.
- **Iteration:** إذا بقيت الحسابات مجردة، أضيف إلى الطلب: “Include a tiny numerical example with one input, one weight, and one bias, and show the calculation step by step.”
- **Why better:** يضيق موضوع الشرح، ويحدد الجمهور واللغة والتسلسل، ويجعل جودة الرد قابلة للتقييم بمعايير واضحة.

### Actual model comparison — ChatGPT vs Claude
تم إرسال نص الـ Improved Prompt الخاص بالشبكات العصبية إلى Claude، كما وصل ردّه كاملاً. لذلك أصبحت المقارنة بين الردين فعلية من ناحية الشرح المحسّن، وليست نتيجة مفترضة.

| Criterion | ChatGPT response | Claude response |
|---|---|---|
| Technical accuracy | شرح تسلسل Forward Propagation ومكونات الشبكة بصورة منظمة. | شرح المكونات والخطوات بشكل صحيح إجمالاً، لكن المثال فيه تناقض: بدأ بعدد غرف = 3 ثم وصف النتيجة بأنها لمنزل بغرفتين. كما أن وصف الوزن الأكبر بأنه يعني دائماً تأثيراً أكبر يحتاج إلى سياق وتبسيط أدق. |
| Simplicity and organization | شرح تدريجي مناسب للمبتدئ مع تنظيم واضح. | شرح واضح ومفصل، مقسّم إلى خطوات ومثال وقاموس وخلاصة. |
| Example and glossary | قدّم مثالاً/توضيحاً للمفاهيم والمصطلحات. | قدّم مثالاً رقمياً مفصلاً وقاموساً جيداً، لكن تناقض عدد الغرف يقلل موثوقية المثال. |
| Follows the prompt | التزم بموضوع Forward Propagation ومستوى المبتدئ. | التزم باللغة والمستوى والمطلوب، ولم يشرح Backpropagation بالتفصيل؛ اكتفى بالإشارة إليه في النهاية. |

**Comparison conclusion:** رد Claude أكثر تفصيلاً في الحسابات الرقمية، بينما كان التنظيم التعليمي واضحاً في الردين. لكن التفصيل لا يعني الدقة تلقائياً: يجب تصحيح التناقض بين 3 غرف وغرفتين في مثال Claude قبل اعتماد المثال. كلا الردين يقدمان أساساً مفيداً لفهم Forward Propagation.

### Additional review of Claude's two other responses
**Prompt 4 — Overfitting and Regularization:**
- نقاط القوة: جدول مقارنة واضح، شرح Generalization، مثال المنازل، وتوضيح L1 وL2 وفكرة معامل λ، مع التنبيه إلى أن Regularization قد يسبب Underfitting إذا كانت العقوبة كبيرة جداً.
- ملاحظات الدقة: Training Error في Overfitting ليس بالضرورة صفراً أو قريباً من الصفر؛ الأدق أنه يكون منخفضاً مقارنةً بـ Test Error. كذلك Good Fit لا يعني بالضرورة أن Training Error وTest Error متساويان، بل أن الفجوة بينهما والأداء على بيانات جديدة يكونان مقبولين. واختيار نموذج من الدرجة الثانية لا يضمن وحده Good Fit.
- التقييم: رد مفيد ومنظم، مع ضرورة تجنب تحويل الأنماط الشائعة إلى قواعد مطلقة.

**Prompt 5 — TensorFlow and Keras:**
- نقاط القوة: وضّح الفكرة العامة للعلاقة بين TensorFlow وKeras، وشرح Define → Compile → Fit، وذكر Optimizer وLoss Function وMetrics.
- ملاحظات الدقة والجودة: جدول المقارنة مشوّه في عدة خلايا، ومثال Python وصل بنصوص ناقصة/مختلطة؛ بعض الأسطر مثل `input_shape` و`model.fit` غير مكتملة، لذلك لا يمكن تشغيل الكود كما وصل. كما أن وصف Keras بأنه مدمج حصراً في TensorFlow تبسيط زائد؛ الصياغة الأدق أن `tf.keras` يوفّر تكامل Keras ضمن TensorFlow.
- التقييم: الشرح النظري مفيد، لكن الكود يحتاج إلى إعادة تنسيق وتصحيح قبل استخدامه عملياً.

---

## Prompt 4 — Explain Overfitting and Regularization
**Source:** Personal study domain — Machine Learning

### Weak Prompt
```text
What is overfitting?
```

### Weak Response Summary
الطلب يطلب تعريف مفهوم واحد فقط ولا يحدد مستوى الشرح أو علاقته ببيانات التدريب والاختبار أو كيفية الحد منه. لذلك قد يكون الرد تعريفاً مختصراً لا يوضح أثر المشكلة على قدرة النموذج على التعميم.

### Improved Prompt (T-C-R-E-I)
```text
You are a Machine Learning tutor.

Task:
Teach me the difference between underfitting, a good fit, and overfitting.

Context:
- I am learning supervised Machine Learning.
- Explain in simple Arabic and keep the English technical terms.
- Assume I know the basic idea of training data and test data.

Requirements:
- Define underfitting and overfitting.
- Explain how training error and test error behave in each case.
- Explain how regularization can help reduce overfitting.
- Give one practical example.
- Do not claim that regularization always improves every model.

Evaluate:
Make sure the explanation distinguishes generalization from memorizing the training data.

Output:
A comparison table, one practical example, and a short recap.
```

### Improved Response Summary — Claude response reviewed
الشرح الذي أرسله Claude كان منظماً ويتميّز بين:
- **Underfitting:** النموذج بسيط أكثر من اللازم، فلا يتعلم الأنماط المهمة؛ ويكون أداؤه ضعيفاً على التدريب والاختبار.
- **Good fit:** يتعلم الأنماط العامة ويحقق أداءً مناسباً على بيانات لم يرها.
- **Overfitting:** يتعلم تفاصيل وضوضاء بيانات التدريب أكثر من اللازم، فيكون خطأ التدريب منخفضاً غالباً بينما يرتفع خطأ الاختبار.

**Regularization** تضيف قيداً أو عقوبة على تعقيد النموذج أو قيم الأوزان بحسب الطريقة المستخدمة، وقد تساعد على تقليل Overfitting. لكنها ليست ضماناً لتحسين كل نموذج أو كل حالة.

### Evaluation → Iteration
- **Evaluation:** الطلب يطلب مقارنة الحالات الثلاث، ويربطها بأخطاء التدريب والاختبار، ويطلب تفسيراً للتعميم (Generalization) ودور Regularization دون مبالغة.
- **Iteration:** إذا لم تتضح العلاقة بين الخطأين، أضيف: “Show a small illustrative table of training error and test error for underfitting, good fit, and overfitting. Label the numbers as illustrative.”
- **Why better:** يحول سؤال التعريف العام إلى درس منظم يمكن تقييمه عبر المفاهيم والمقارنة والمثال.

---

## Prompt 5 — Understand TensorFlow and Keras in a Neural Network Workflow
**Source:** Personal study domain — Neural Networks

### Weak Prompt
```text
What are TensorFlow and Keras?
```

### Weak Response Summary
السؤال لا يحدد إن كان المطلوب تعريفاً نظرياً أم شرحاً عملياً، ولا يوضح علاقة الأداتين ببناء الشبكات العصبية وتدريبها. قد ينتج عنه تعريفان منفصلان من دون توضيح سير العمل.

### Improved Prompt (T-C-R-E-I)
```text
Act as a practical Python and Machine Learning instructor.

Task:
Explain the relationship between TensorFlow and Keras in the workflow of building a simple neural network.

Context:
- I know basic Python.
- I have started studying neural networks and model training.
- Explain in simple Arabic, keeping the English technical terms.

Requirements:
- Explain what TensorFlow is.
- Explain what Keras is.
- Explain how Keras can be used with TensorFlow to define and train a model.
- Clarify the difference between defining a model, compiling it, and training it.
- Include a tiny illustrative Python example, and explain each important line.
- Keep the example beginner-friendly.

Evaluate:
Do not describe TensorFlow and Keras as two unrelated competing tools. Explain their practical relationship accurately.

Output:
1. A short conceptual explanation.
2. A simple workflow: Define → Compile → Fit.
3. A small Python example.
4. A glossary of key terms.
```

### Improved Response Summary — Claude response reviewed
شرح Claude أن **TensorFlow** إطار عمل (Machine Learning framework) للحسابات وبناء النماذج وتدريبها، وأن **Keras** واجهة عالية المستوى لبناء الشبكات العصبية بطريقة أبسط، ويمكن استخدامها مع TensorFlow كواجهة لبناء النموذج.

سير العمل الأساسي:
1. **Define:** تحديد بنية النموذج والطبقات.
2. **Compile:** تحديد طريقة التحسين (Optimizer) ودالة الخسارة (Loss) والمقاييس (Metrics).
3. **Fit:** تدريب النموذج على بيانات التدريب.

مثال توضيحي مختصر:
```python
import tensorflow as tf

model = tf.keras.Sequential([
    tf.keras.layers.Dense(8, activation="relu", input_shape=(4,)),
    tf.keras.layers.Dense(1, activation="sigmoid")
])

model.compile(
    optimizer="adam",
    loss="binary_crossentropy",
    metrics=["accuracy"]
)

# model.fit(X_train, y_train, epochs=10)
```
يعرّف المثال نموذجاً متسلسلاً بطبقتين، ثم يحدد إعدادات التدريب في `compile()`، بينما يبدأ التدريب فعلياً عند استدعاء `fit()` مع بيانات مناسبة.

### Evaluation → Iteration
- **Evaluation:** يوضح الرد العلاقة العملية بين TensorFlow وKeras، ويفصل بين تعريف النموذج وتجهيزه وتدريبه. المثال توضيحي ويتطلب بيانات `X_train` و`y_train` مناسبة قبل تشغيل `fit()`.
- **Iteration:** أضيف إلى الطلب: “Explain the purpose of the optimizer, loss function, and metric separately, and state the expected input shape for the example.”
- **Why better:** يحدد سياق الاستخدام والمستوى المطلوب ويطلب شرح خطوات العمل، بدلاً من الاكتفاء بتعريف الأداتين.

---

## Final Submission Checklist

- [x] تم توثيق خمسة Prompts.
- [x] تضمّن الملف تمرينين من Lab (Exercise 1 وExercise 4).
- [x] تم توثيق أمثلة من مجال دراسة Machine Learning.
- [x] تم حساب رواتب الموظفين والتحقق من اختبارات Two Sum المذكورة.
- [x] تم إجراء مقارنة فعلية بين ChatGPT وClaude في Prompt 3 وتوثيق الملاحظات.
- [ ] مراجعة قالب المدرّب `week-01-prompts-template.md` إن كان متاحاً، والتأكد من مطابقة التنسيق المطلوب.
- [ ] رفع الملف إلى `week-01/prompts.md` داخل مستودع GitHub باسم `sharafai-ai-track`.
- [ ] إرسال رابط المستودع في قناة التسليم التي حدّدها المدرّب.

## Important Note
ملف `battle_urls_sample.txt` عينة لتحدي Prompt Battle وليست بديلاً عن توثيق الـ five prompts. لم تتم إضافة ادعاء بحل أو تقييم Prompt Battle ضمن هذا الملف.
