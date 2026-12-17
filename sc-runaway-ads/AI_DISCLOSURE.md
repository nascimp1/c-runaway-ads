# AI Disclosure

I used Claude to help me code this project. Claude coded drafts of Python code and explained what the code did. I ultimately edited some cells and decided what to keep. The writing and analyses are mine.


## Prompts used 

|- - - -  -|
| Select columns about family, location, and sex for the Pandas file |
| | Remove duplicate ads by matching the words in the ads  |
|  Show me if some runaways show up more than others (after removing duplicates) |
| Make keyword selections for descriptions, family and places, and a function comparing how often men and women are mentioned in those ads
|  Print sample ads that mention family so I can check my keywords |
|  Chart how often men's and women's ads mention each place, with n on each bar |
|  Compare where men and women were thought to be, depending on whether the ad mentions family |
| Estimate each runaway's age and group the ages by decade and sex |

## Instances where I overrode the AI

- **Removing reprints.** The first method the AI suggested for removing duplicate data was giving me back the same people across multiple ads, so I had to re-ask AI to come up with a more strict version of it. 
- **Place categories.** I decided to other states and the North into one "travelling elsewhere" category instead of the verbose method AI was doing, of multiple spaces. This made it clearer whether enslaved people were staying near their plantation or not.
- **Checking the keywords by reading.** I eventually removed some words that did not mention family but AI had put it as such (e.g., on boat).