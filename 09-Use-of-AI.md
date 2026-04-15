Chris: 

To begin with, I search the web instead of using AI if I feel that the good old search will give me a reasonable answer already.

I ask AI for sample code on how to perform a specific task without giving it my script or context.  I then try to understand the generic code given,  decide on the option to take, and customize the given generic code to fit in to my context and my script manually.  For example:

```
Prompt:
How to list percentages with value > 50 in the following python and pandas code: 
print((df_results.isnull().mean()*100).round(2).to_string())

Answer:
print((df_results.isnull().mean() * 100).round(2). loc[lambda s: s > 50].to_string())

Or clearer:
na_pct = (df_results. isnull().mean() * 100).round(2)
high_na = na_pct[na_pct > 50]
print(high_na.to_string())

```

I also ask AI to explain error messages (stripped of personal e.g. machine and folder names and project data) to me.  For example:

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

I use small language models (SLM, with less than 10B parameters) locally hosted on my laptop (with Ollama, LMStudio) for answers as much as possible before using large language models online.

I do NOT use AI agents that code autonomously for this project.  I do NOT ask AI to write complete, project-specific code on my behalf.  I do NOT expose project-specific data structure or data values to AI, although the data set in our case is public and not sensitive.  I do NOT pass the data set to AI and ask it to analyze the data on its own.  I do NOT ask AI to write (e.g. conclusions) for me.  I do NOT integrate AI with my IDE.

Tell me if I am being dumb, or if this is what you expect from students in a class!  On the other hand if AI can or should be used further in a learning context please let me know as well so I can use more of it!


