While developing any software, a good workflow is very important to keep track of the bigger picture and get the work done effectively [[1]](#1)[[2]](#2). It helps to stay organized and keeps developers motivated because their work is quickly being used [[1]](#1) this cuts development time and improves performance [[2]](#2).  
While the actual steps in a software development workflow vary from article to article [[1]](#1), [[2]](#2), [[3]](#3), these general stages are similar and can be summarized as follows:  

- Planning / Requirement Analysis [[2]](#2)[[3]](#3)
- Product Design [[2]](#2)[[3]](#3)
- Development [[1]](#1)[[2]](#2)[[3]](#3)
- Testing [[2]](#2)[[3]](#3)
- Deployment [[1]](#1)[[2]](#2)[[3]](#3)
- Maintenance  [[1]](#1)[[2]](#2)[[3]](#3)  

In the case of Appollon the first two stages, Planning and Product Design, are already covered in the [prototyping](prototyping) part of this wiki and will thus not be explained here.

## Different Approaches
There are multiple different models as described by Kendra Risener in his study [[4]](#4).  
It is outside of the scope of this wiki to explain the these because, in the case of Appollon, since there are only two developers involved it seemed unnecessary to follow any principles to strictly.

## Workflow in Appollon
Instead it was decided to follow an approach loosely inspired by SCRUM:  

As the first step it was necessary to define features wanted in the application to read more about this, refer to [this](prototyping) wiki page.  

After that a prototype of the site had to be developed, this process is described in the Prototyping-Section of the wiki.  

The Development step was achieved by defining features that should be implemented in this Github using Issues. This is comparable to stories in SCRUM [[5]](#5). These features were then realized in a branch from the default, which was main. In the case of Appollon both developers, Tim and Jonas, had one branch, in which they implemented the feature they were working on. This is not the way things are done in SCRUM, here each feature would be in its own separate branch [[6]](#6). It was chosen not to follow this pattern, because each developer would always focus on one feature, complete it, merge into main and then use their personal branch for the next feature, thus achieving the same result.

Testing did not take place as a separate stage, features were tested by both developers after implementation. 

The Deployment stage has its own [wiki page](deployment) discussing the strategies and problems involved.

Since the site is not yet finished the maintenance step has not been reached.

## Quality Control in Appollon
To avoid bugs and improve code quality in Appollon there are a few quality control measures in place. Quality Control is, in comparison to Quality Assurance, describes more basic testing to keep code quality higher [[7]](#7). This can be done automatically by using a code linter together with a Github action.

### Code Linters
A code linter is a dedicated program that detects errors in code [[7]](#7) and point these out. Linters are language specific, as they define very specific rules, that are only applicable to the programming language that the linter was written for [[7]](#7).  

### GitHub Actions
GitHub describes GitHub Actions as a "continuous integration and continuous delivery platform"[[8]](#8). It allows for the creation of pipelines, that are run by GitHub Workers [[8]](#8).

## Resources
<a id="1">[1]</a> Vishal Pallerla 2022 [Why You Should Invest In Developer Workflow Optimization](https://www.devzero.io/blog/why-you-should-invest-in-developer-workflow-optimization) accessed 26.07.2023  
<a id="2">[2]</a> Victoria Puzhevichm 2022 [How to Create an Optimized Software Development Workflow](https://scand.com/company/blog/optimize-development-workflow/) accessed 26.07.2023  
<a id="3">[3]</a> Andreja Velimirovic 2022 [What is SDLC? Understand the Software Development Life Cycle](https://phoenixnap.com/blog/software-development-life-cycle) accessed 26.07.2023  
<a id="4">[4]</a> Kendra Risener 2022 [A Study of Software Development Methodologies](https://scholarworks.uark.edu/cgi/viewcontent.cgi?article=1105&context=csceuht) accessed 26.07.2023  
<a id="5">[5]</a> Claire Drumond [What is scrum and how to get started](https://www.atlassian.com/agile/scrum) accessed 26.07.2023  
<a id="6">[6]</a> Dan Radigan [Branching strategy: a path to greatness](https://www.atlassian.com/agile/software-development/branching) accessed 26.07.2023  
<a id="7">[7]</a> Mahipal Nehra 2020 [Software quality control with code linters](https://www.decipherzone.com/blog-detail/software-quality-control-code-linters) accessed 26.07.2023  
<a id="8">[8]</a> GitHub Docs [Understanding GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions) accessed 26.07.2023  