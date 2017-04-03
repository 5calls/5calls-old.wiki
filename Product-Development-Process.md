# How do we decide what to build?
5calls is always growing and adding new features to improve the product. This page outlines how that process works. In general, it can be thought of as a funnel with 3 parts: Ideation, Commentary, and Implementing.

## Ideation
All features start as ideas. These ideas can come from multiple places:
* Project organizers bounce ideas around offline
* Contributors discuss ideas on slack
* The community opens issues in the Github repo.
* Users email us with ideas.

The point of this phase of the funnel takes in ideas and turns out feature requirements. This is achieved through discussions with project organizers, which will help flesh out the the goals for what the feature should accomplish, how it will work, and how it will fit within the existing and future product featureset. It is a *non-goal* to specify how the feature will be implemented or look, although some rough guidelines/ideas may arise and should be captured. 

This discussion should result in a clear set of requirements, which should be captured in a [feature spec](https://paper.dropbox.com/doc/5-Calls-Feature-Specification-Template-rVpWvQMHYMzCeZ764Att3). Make a copy of the template and record the discussion in this document. We don't care what tools you use to collaborate on the document, so long as it can be collaborated on by you and the project team members. Dropbox Paper or Google Documents are both fine choices.

A feature will only enter the next phase of the funnel once the following is true:
- [ ] A [feature spec](https://paper.dropbox.com/doc/5-Calls-Feature-Specification-Template-rVpWvQMHYMzCeZ764Att3) has been created and filled out
- [ ] The feature has been reviewed and prioritized by project organizers
- [ ] Project organizers have approved and marked ready for comment.

It's possible for an idea to be great and in line with what we want to do, but not something we'll work on in the short term. In which case, it will remain in this phase, and be moved along when the team is ready for it.

## Commentary
Once a feature idea has been approved, feature spec will be posted in the [#feature-rfc](https://5calls.slack.com/messages/C4T7SUDPD/) channel on slack. If you're not yet on our slack, you should [request an invite](mailto:hello@5calls.org). From there, the team will start reviewing and commenting on the proposed feature. There are two main goals of this process:
1. Fully specify how the feature will be implemented and integrated with the existing product.
2. Find an owner for the feature.

The owner will be responsible for driving the feature through this commentary period. Discussion on the feature can take place in slack or on a Github issue for the feature. Results and decisions should be recorded in the feature spec document. The completed feature spec should include:

- [ ] List of systems which will be modified and details of those proposed modifications
- [ ] Task breakdown and proposal for who will be working on what.

When the owner thinks that the kinks have been ironed out and is ready to start implementing the feature, they should request a final review by a project organizer and then it can move into implementation. At this point, if not already, a Github issue should be created for the feature and added to our [waffle board](https://waffle.io/5calls/5calls), in the "Ready" column. 

## Implementation
When a feature is ready for implementation, the owner should create an issue for the feature (if one doesn't already exist), linking to the feature spec. If the feature is complex enough that multiple people will be working on it or the work will be broken down into several separate pieces of work (multiple PRs are expected), then the owner should create multiple issues for each part of the work. 

Once issues have been created, the development process can begin. Our development process is outlined in our [Contributor Guidelines](/5calls/5calls/blob/master/CONTRIBUTING.md) document.