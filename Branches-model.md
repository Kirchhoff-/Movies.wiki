![Branches model](https://user-images.githubusercontent.com/10849960/229728173-e76436e3-b238-48f0-918c-ff8501ce6ae2.jpg)

Inspired by [Three-branches release model: Master-Candidate-Live](https://www.youtube.com/watch?v=G6-OKD58czQ)

There are four main branches: 
- `prod`. Contains code of the current production version of the application. From that branch created a build for google play and other stores. Release tags are added to the commits of this branch;
- `master`. Code that passed all reviews and code quality checks but not released to the store yet;
- `rc-x.y.z`. Branch for the current sprint, to this branch merges all code that created during this sprint. After finished the sprint this branch merged to `master`;
- `issue-xxx`. "Work" branch for correspondent issue. In such branches, developers work on specific tasks. Can contain as many commits as needed. After finishing the work this branch merges with `rc-x.y.z` via squash. 