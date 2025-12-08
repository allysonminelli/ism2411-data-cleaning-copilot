Reflection

What copilot generated
To create my scripy I used Github copilot to generate two of the functions, load_data() and clean_column_names().
I started each function with a clear descriptive comment explaining what I wanted the function to do Copilot produced a reasonable draft version for both functions.
For example , copilot suggested a simple pd.read_csv() implementation for load_data() and a basic  .str.lower() and .str.replace() pipeline for clean_column_names().

What I modified 

Although copilot gave me usable starting points I adjusted the code to better fit the needs of the assignment. In clean_column_names, I added .str.strip() and replaced both spaces  and hyphens with 
underscores to ensure consistency. I also renamed some variables, added .copy(0 to avoid warnings and expanded the docstrings so the function matched the structure describes in the assignement. These
modifications helped me to understand the logic instead of simply accpeting the first suggesttion

What I learned
This project helped me understand how common data cleaning tasks work in python especially stripping whitespace, handling missing data, and removing invalid rows. I also learned how copilot 
can speed up development while still requiring human judgement. One example was the midding value handling , copilot suggested  dropping all missing rows, but I changed it to a mix of dropping and
filling, which made the results more reasonable. Overall, I learned that copilot is helpful for scaffolding ideas but the final logic should always be reviewed and refines along with being aligned 
woth project requirements.
