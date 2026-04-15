Chris: I ask AI to:

- explain error messages stripped of personal and project data.  For example:

> what does this error mean?
> in pearsonr(x, y, alternative, method, axis)
> 669 return xp.finfo(type_)
> 670 except (ValueError, TypeError):
> -- > 671 return xp.finfo(type _. dtype)
> AttributeError: 'numpy.dtypes.ObjectDType' object has no attribute 'dtype'

- for sample code on how to perform a specific task, then decide on the option to take and customize the chosen generic code in the context of my script.  For example:

how to list means with value > 50 in the following python and pandas code: print((df_results.isnull().mean()*
100).round(2).to_string())

Do this:

One-liner:

3s V

python

print((df_results.isnull().mean() * 100).round(2). loc[lambda s: s > 50].to_string())

Or clearer:

python

na_pct = (df_results. isnull().mean() * 100).round(2)
high_na = na_pct[na_pct > 50]
print(high_na.to_string())
***
