## Member: Egemen Kaplan - Web Team

## Responsibilities

My responsibilities were:

- Being a member of the web team and contributing to the web app code base
- Reviewing pull requests mainly done by the web team.

## Main Contributions

Unlike the work prior to Milestone 1, I stopped creating the lab reports for the team because it was a heavy burden during lab hours. Instead, I recommended that we use Notion as a group to collectively create lab reports. This was really convenient because Notion directly saves everything in Markdown format, allowing us to collaboratively create our lab reports and directly copy-paste them into our Github Wiki.

During the period between Milestone 1 and Milestone 2, I continued implementing a large part of our web app: Geolocation views and API integrations, parts of the Spot(previously called Post) views and integration of all Spot CRUD endpoints, integrations of CRUD endpoints for Timeline and Profile Views.

Our Web team lost some blood at the beginning of the semester and had an inexperienced member that could not contribute much to our code base. All of this caused some problems in our web development. I took my time to teach our inexperienced member how to use our development environment more efficiently and tried to give her as much feedback as I could so that we can have more manpower during the development later on.

I continuously reviewed pull requests done by the entire team in the areas where my own capabilities allowed me to do correct reviews. 

I helped the deployment of our project for the Milestone 2 and prepared the API documentation for the report.

## Code Related Issues:

1. [#343](https://github.com/bounswe/bounswe2023group8/issues/343) - Web - This issue is for implementing the view for “Updating a Post” (now called Spot)
2. [#347](https://github.com/bounswe/bounswe2023group8/issues/347) - Web - This issue is for implementing our geolocation system which uses [Google Maps Javascript API](https://developers.google.com/maps/documentation/javascript) to display the map on our platform and [Google Geocoding Service](https://developers.google.com/maps/documentation/javascript/geocoding) to transform coordinates into addresses that our users can select for their Spots.
3. [#357](https://github.com/bounswe/bounswe2023group8/issues/357) - Web - I wanted to teach Miraç how to use React and our Bootstrap framework because she was using it for the first time and struggling with it. We went over parts of her previous work, fixing some of them, and after she learned a bit, she completed rest of the fixes.
4. [#380](https://github.com/bounswe/bounswe2023group8/issues/380) - Web - This issue is for integrating our Spots with their CRUD endpoints. This issue was incomplete at the beginning because our backend had some problems and the endpoints did not arrive in time. It was later solved partially in the PR [#397](https://github.com/bounswe/bounswe2023group8/pull/397) at first. Later, I opened the issue [#424](https://github.com/bounswe/bounswe2023group8/issues/424) to complete the missing parts.
5. [#391](https://github.com/bounswe/bounswe2023group8/issues/391) - Web - Our Spot and Geolocation views had no connection between them. This issue was about connecting them together. 
6. [#418](https://github.com/bounswe/bounswe2023group8/issues/418) - Web - This issue is for integrating the Profile Page with its CRUD endpoints. 
7. [#422](https://github.com/bounswe/bounswe2023group8/issues/422) - Web - This issue is for integrating the Timeline Page with its CRUD endpoints.
8. [#424](https://github.com/bounswe/bounswe2023group8/issues/424) - Web - As explained above, integrating Spots with their CRUD endpoints was delayed. This issue is for finalizing the missing parts. 
9. [#425](https://github.com/bounswe/bounswe2023group8/issues/425) - Web - This issue is for implementing the General Search functionality(both UI and backend integration). Due to my problems prior to the Milestone 2, Bahri resolved this issue instead of me.
10. [#482](https://github.com/bounswe/bounswe2023group8/issues/482) - This issue is about dockerizing our app and deploying it on EC2. We worked on this with Baki.

## Management Related Issues

1. [#505](https://github.com/bounswe/bounswe2023group8/issues/505) - I used our group’s Postman account to make example calls and save them as examples. Postman has automated documentation function, which allowed me to prepare our API documentation for the Milestone 2.

## All my pull requests:

### Created:

1. [#355](https://github.com/bounswe/bounswe2023group8/pull/355), [#430](https://github.com/bounswe/bounswe2023group8/pull/430) - I added our lab reports to our repo.
2. [#383](https://github.com/bounswe/bounswe2023group8/pull/383) - Created this PR for the implementation I made regarding the issue [#347](https://github.com/bounswe/bounswe2023group8/issues/347).
3. [#385](https://github.com/bounswe/bounswe2023group8/pull/385) - Created this PR for fixing some of the mistakes in our Router, which were caused by some previous PRs that were merged into our web-master branch.
4. [#397](https://github.com/bounswe/bounswe2023group8/pull/397) - This PR has implementations resolving the issues [#343](https://github.com/bounswe/bounswe2023group8/issues/343), [#380](https://github.com/bounswe/bounswe2023group8/issues/380), [#391](https://github.com/bounswe/bounswe2023group8/issues/391).
5. [#472](https://github.com/bounswe/bounswe2023group8/pull/472) - This PR has implementations resolving the issue [#418](https://github.com/bounswe/bounswe2023group8/issues/418).
6. [#480](https://github.com/bounswe/bounswe2023group8/pull/480) - This PR has implementations resolving the issue [#424](https://github.com/bounswe/bounswe2023group8/issues/424).
7. [#481](https://github.com/bounswe/bounswe2023group8/pull/481) - This PR merges our web-master branch with our main branch as a preparation for the Milestone 2.
8. [#490](https://github.com/bounswe/bounswe2023group8/pull/490) - This PR has implementations resolving the issue [#422](https://github.com/bounswe/bounswe2023group8/issues/422).

### Reviewed:

1. [#363](https://github.com/bounswe/bounswe2023group8/pull/363), [#364](https://github.com/bounswe/bounswe2023group8/pull/364), [#365](https://github.com/bounswe/bounswe2023group8/pull/365), [#386](https://github.com/bounswe/bounswe2023group8/pull/386), [#389](https://github.com/bounswe/bounswe2023group8/pull/389), [#393](https://github.com/bounswe/bounswe2023group8/pull/393), [#401](https://github.com/bounswe/bounswe2023group8/pull/401), [#403](https://github.com/bounswe/bounswe2023group8/pull/403), [#429](https://github.com/bounswe/bounswe2023group8/pull/429), [#431](https://github.com/bounswe/bounswe2023group8/pull/431), [#436](https://github.com/bounswe/bounswe2023group8/pull/436), [#445](https://github.com/bounswe/bounswe2023group8/pull/445), [#448](https://github.com/bounswe/bounswe2023group8/pull/448), [#456](https://github.com/bounswe/bounswe2023group8/pull/456), [#476](https://github.com/bounswe/bounswe2023group8/pull/476), [#479](https://github.com/bounswe/bounswe2023group8/pull/479), [#483](https://github.com/bounswe/bounswe2023group8/pull/483), [#491](https://github.com/bounswe/bounswe2023group8/pull/491) - Reviewed these pull requests and encountered no problem.
2. [#432](https://github.com/bounswe/bounswe2023group8/pull/432) - While reviewing this pull request for the backend, I noticed that there was a missing field in a class and all the relating endpoints for this class. I requested that the missing part should be completed. The merge was done successfully after the revision.
3. [#455](https://github.com/bounswe/bounswe2023group8/pull/455) - This pull request was related to the issue [#357](https://github.com/bounswe/bounswe2023group8/issues/357). I taught Miraç some React and showed her some of her past mistakes and how she can fix them at the beginning. After some time, she came with decent enough fixes and I reviewed them. There were some conflicts that were not solvable on the online editor. So I pulled the changes in my local, resolved the conflicts and completed the merge.

### Additional Information

In the last weekend before the Milestone 2, I had some health problems and I couldn’t work much until the last day. This caused a delay on our web development and we missed our deadlines. I apologize for the troubles I caused to our team.