It is an amazing tool industrializing many mundane EDA tasks.  Something to be aware of based on our limited experience using it in this project as of 14.04.2026 though!

- The generated report in HTML offers interactions and deeper dives into the data set.  Be sure to check them out instead of just looking at the front page!

- The report in HTML format does not allow further annotations or comments to the analysis.  Notes and conclusions must be written somewhere else.

- It runs only with older versions of Python before 3.12.  We have to downgrade our Python installation to 3.11.9 in order to use it.  For reasons see:  https://github.com/Data-Centric-AI-Community/ydata-profiling/issues/1618.  

- It uses older versions of Python packages instead of the latest ones.  For example it downgraded our installation of pandas from 3.0.2 to 2.3.3.  
