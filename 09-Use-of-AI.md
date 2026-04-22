Here is how Chris uses AI in this project as of 04.2026:

To begin with, I still search the web instead of using AI if I feel that search will give me an answer already.  I must admit that in a coding session after repeatedly not finding what I want with search and started using AI, it is very tempting to continue with AI instead of going back to search.

I ask AI for sample code on how to perform a specific task.  I then try to understand the generic code given, decide on the option to take, and customize the given generic code to fit in to my context and my script manually.  For example:

```
Prompt:
How to list percentages with value > 50 in the following python and pandas code: 
print((df_results.isnull().mean()*100).round(2).to_string())

Answer:
print((df_results.isnull().mean() * 100).round(2). loc[lambda s: s > 50].to_string())

Or clearer:
na_pct = (df_results.isnull().mean() * 100).round(2)
high_na = na_pct[na_pct > 50]
print(high_na.to_string())

```

I also ask AI to explain error messages (stripped of personal data e.g. machine and folder names) to me.  For example:

```
Prompt:
What does this error mean?
in pearsonr(x, y, alternative, method, axis)
669 return xp.finfo(type_)
670 except (ValueError, TypeError):
671 return xp.finfo(type _. dtype)
AttributeError: 'numpy.dtypes.ObjectDType' object has no attribute 'dtype'

Answer:  
That error means one or both inputs to pearsonr are non-numeric (object dtype, e.g., strings, 
mixed types, or pandas objects), so SciPy can't get a numeric floating dtype.  

```

Last but not least I ask AI about statistical theories:

```
Prompt:
What does a correlation value of 0.5 mean - in social science context, with survey data, 
when one-hot encoding is being used?

Answer:
A correlation value less than 0.5 generally indicates a weak to moderate relationship between 
two variables, depending on the sign (positive or negative) and the context of your data.  
Since you are working with one-hot encoded data (dummy variables) in a social science context, 
here is how to interpret values below 0.5:

1. The Magnitude (Strength)

Correlation coefficients () range from -1 to +1.

0.0 – 0.3 (or -0.3): Very Weak / Negligible. 
There is almost no linear relationship. Knowing the value of one variable tells you very little 
about the other.

0.3 – 0.5 (or -0.3 to -0.5): 
Weak to Moderate. There is a discernible trend, but it is not strong. Many other factors are 
influencing the outcome.

>0.5: Moderate to Strong. 
(Though in social science/survey data, >0.5 is often considered quite strong).  
Key Takeaway: If your correlation is 0.4, it means there is a slight tendency, but the relationship 
is not reliable enough to make strong predictions on its own.

2. The Context of One-Hot Encoding (Crucial)

You are correlating dummy variables (0 or 1) against a continuous variable.

Mathematical Limit: Because dummy variables only take two values (0 and 1), the maximum possible 
correlation they can have with a continuous variable is often lower than correlations between two 
continuous variables.

Interpretation: A correlation of 0.3 for a dummy variable might actually be statistically significant 
and meaningful in this context. Don't dismiss 0.3–0.4 too quickly: In survey data, finding a correlation 
of 0.4 is often a strong signal, even if it looks "weak" compared to textbook examples of height vs. weight.

```

The answers on social science data and the typical view of 0.5 match what I learnt in the last machine learning class.  AI's opinion on correlation values 0.3, 0.4 in social science and survey data contexts are new to me though.  This are the parts which I need to read further elsewhere and ask my classmates and teachers about.

I use small language models (SLM, with less than 10B parameters e.g. codellama, gemma4) locally hosted on my laptop (with e.g. Ollama, LMStudio) for answers as much as possible before using privacy-respecting large language models online.  These small models are getting reasonably good since the last 5 months.  Privacy-respecting online LLMs I use are Proton Luma, Mistral Le Chat, and Duck.ai.

I do NOT integrate AI with my IDE.  I do NOT use autonomous AI agents that code on its own.  I do NOT ask AI to code the EDA on my behalf.  I do NOT pass the data set itself to AI and ask it to analyze the data on its own.  I do NOT ask AI to write (e.g. conclusions) for me.  I do NOT ask AI to review my conclusions.

Tell me if I am being dumb, or if this is what you expect from students in a class!  On the other hand if AI can or should be used more/further in a learning context please let me know as well so I can use more of it!

<hr>

Kind and actionable feedback from teacher Bo on 19.04.2026, matching use cases with persona!  Quote:

```

...this is just my point of view.  ...there is a spectrum of use cases between learning and 
productivity. You can kind of project personas onto the LLMs, with "tutor" for learning and 
"worker" for implementations. You can get the different responses by using different prompts 
and tools.

Talk to the "tutor" when you need advice, e.g., when you are stuck trying to implement something, 
when you want an explanation of a method or algorithm, etc. Don't ask it to just solve the problem 
for you. Still looking up, verifying and expanding on the information through web search is also 
a good idea, e.g., often worth to look up the documentation when you learn about a new pandas or 
scikit-learn function.

Talk to the "worker" when you know exactly what you want and just look for the execution of the 
plan. Discuss the plan, create specifications (which you can do in cooperation with the coding 
agent), then ask it to implement the code. You will need to review everything in depth, and it 
requires the personal experience to both prompt the agent and understand if it did the right thing.

I would use the LLMs depending on what I'm trying to do at different points in time. Stick to 
the tutor approach as you are learning new things, but then at least dip your toe in trying to 
use a coding agent to quickly spin up a small project to get a feeling of how that works (and/or 
fails).

```

Further readings I noticed on the nemesis persona and productive friction at:

https://www.bbc.com/future/article/20260417-ai-chatbots-could-be-making-you-stupider
