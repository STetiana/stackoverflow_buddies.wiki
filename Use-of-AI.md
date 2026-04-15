Chris: 

I ask AI to:

1. Explain error messages stripped of personal and project data.  For example:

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
mixed types, or pandas objects), so SciPy can't get a numeric floating dtype.  Quick diagnostic 
+ fixes:

1. Check dtypes and sample values
...
...

```

2.  I also ask AI for sample code on how to perform a specific task without giving it my script or context.  I then decide on the code option to take, and customize the given generic code to fit in to my context and my script manually.  For example:

```
Prompt:

How to list percentages with value > 50 in the following python and pandas code: 

print((df_results.isnull().mean()*100).round(2).to_string())

Answer:

Do this:

One-liner:

print((df_results.isnull().mean() * 100).round(2). loc[lambda s: s > 50].to_string())

Or clearer:

na_pct = (df_results. isnull().mean() * 100).round(2)
high_na = na_pct[na_pct > 50]
print(high_na.to_string())

```