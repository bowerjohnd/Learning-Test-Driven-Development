# Learning Test-Driven Development

Learning Test-Driven Development, 1st Edition, Saleem Siddiqui © 2022, O'Reilly Media

"A Polyglot Guide to Writing Uncluttered Code"
(Go, JavaScript, and Python)

Part 1 of 4, completed. Similar to the "in easy steps" books, the chapters in this module go through simple easy-to-follow steps. There is a list of features to implement into one application and each chapter knocks off one feature in the list. You start each feature with a failed test, then implementing the feature one step at a time until it passes with the bare minimum working code.  

Part 2 of 4, completed. The author does a good job explaining why separating tests from production code is important. Each language has it's own chapter: Go refactoring required extra attention to detail changing the tests from using struct to using func, JavaScript went fairly easy, and Python refactoring was super simple. Overall this was a quick part of the book, meant to just separate the tests from the production code.

Part 3 of 4, completed. Continuing to add functionality to our program, the author briefly explains Domain Driven Design when we further separate features into their own files while maintaining dependencies. Hashmaps have now been included and we have improved error handling. This part had a lot more Refactoring, with all the Red/Green tests along the way.

Part 4 of 4, completed. CI/CD is explained and we set up a CI workflow on github. Since this book was published five years ago, I had to make changes to the CI yaml scripts (with the help of google), by using updated versions and moving a line or two around, to get the Go and JS workflows to pass their runs. Python worked fine. The final chapter is used for thought provoking different ways we could have worked the project, as well as tools to analyze code metrics like cyclomatic complexity in each language. 
