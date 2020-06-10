- After a sprint create a pre-release first which has a lifetime of 1-2 weeks to ensure that we did not publish unstable package versions. Hotfix should then target the pre-release branch. After the time period the pre-release branch will become the new master branch and a official nuget package is released

- When finding show stopper bugs in the current release use a hotfix branch to fix it. Don't publish nuget packages manually because it is not visible in the commit log

- Implement a changelog process