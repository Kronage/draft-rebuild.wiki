# Overview

Living document. High level overview of project design/scope/resources.

## Architecture overview
```
                        +--------------------------+
                        |                          |
                        |  Lambda Function (Ruby)  |
                        |       Runs Daily         |
                        |                          |
                        +------------+-------------+
                                     |
                                     |
                                     |
                                     v
 +--------------+         +----------+---------+
 |              +<--------+                    |
 |  PHP Server  |         |  Database (MySQL)  |
 |    AWS S3    |         |      AWS RDS       |
 |              +-------->+                    |
 +------+-------+         +--------------------+
        |
        |
        |
        |
        v
 +------+------+
 |             |
 |  Front-End  |
 |   HTML/JS   |
 |             |
 +-------------+
```
The crux of our application will be:
* A lambda function that scrapes box office data for us, then inserts that into our database
  * [AWS Lambda](https://en.wikipedia.org/wiki/AWS_Lambda) is a serverless process that can run on a daily interval, making it a perfect tool for grabbing our data.
  * We'll use the Ruby configuration here to learn that sweet Ruby code
* MySQL database
* Server running a LAMP stack
  * Linux, Apache, MySQL, PHP
  * PHP will return our front-end pages for the client to interact with

## Next Steps
1. Decide on our feature set (project scope)
2. Design a database schema to accommodate our features
3. Build the box office scrapper
4. Build the front-end design
5. Build out all the server logic needed to connect the front-end and the database in a meaningful way
Steps 3-5 can be done concurrently, and will all be broken up into dozens of subtasks. Database changes will be needed to be made along the way, can't plan everything 100% out of the gate.

## Learnin'
I (Erik) will build out the initial tickets, and as a part of that will detail the contextual knowledge needed to complete it, so it will be clear what to cover and brush up on for each ticket. We'll want to follow industry standard practice for workflow, as it'll help cement those skills as well as help the learning process for code:
1. **Create a ticket** for a feature or bugfix
2. **Create a branch** from master in our git repository referencing that ticket
3. Write, **commit**, and **push **your code
4. Create a **Pull Request** from your branch to master
5. We'll all **review** the PR and make comments if changes are needed, otherwise approve it
6. **Merge** into master
7. Rinse and repeat until project is done

## Useful Resources
* You'll probably navigate to this via Google -- [MDN](https://developer.mozilla.org/en-US/) is the gold standard for front-end HTML/CSS/JS documentation
* [Vim Cheatsheet](https://devhints.io/vim)
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)