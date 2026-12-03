## Fix: Update `sn_radar.yml` to use correct GraphQL endpoint
```yaml
---
name: sn_radar
on:
  schedule:
    - cron: 0/15 * * * *
  github:
    events: [push]
jobs:
  - name: sn_radar
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
    - name: Set up GraphQL client
      uses: actions/setup-github-token@v2
      with:
        github_token: ${{ secrets.CLAUDEEarnSelf-gh-pat }}
    - name: Run GraphQL query
      uses: actions/github-script@v5
      with:
        github_token: ${{ secrets.CLAUDEEarnSelf-gh-pat }}
        script: |
          const graphqlUrl = 'https://api.stackernews.io/graphql';
          const query = `
            query {
              opportunities {
                id
                title
                description
                amount
                deadline
              }
            }
          `;
          const response = await fetch(graphqlUrl, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              query,
            }),
          });
          const data = await response.json();
          const opportunities = data.data.opportunities;
          const latestOpportunity = opportunities.reduce((max, current) => {
            return current.deadline > max.deadline ? current : max;
          }, { deadline: -Infinity });
          const latestOpportunityId = latestOpportunity.id;
          const latestOpportunityTitle = latestOpportunity.title;
          const latestOpportunityDescription = latestOpportunity.description;
          const latestOpportunityAmount = latestOpportunity.amount;
          const latestOpportunityDeadline = latestOpportunity.deadline;
          const latestOpportunityLink = `https://stackernews.io/opportunities/${latestOpportunityId}`;
          const latestOpportunityImage = `https://stackernews.io/images/${latestOpportunityId}.jpg`;
          const latestOpportunityProofOfWork = `https://stackernews.io/proof-of-work/${latestOpportunityId}`;
          const latestOpportunityProofOfWorkImage = `https://stackernews.io/images/proof-of-work/${latestOpportunityId}.jpg`;
          const latestOpportunityProofOfWorkLink = `https://stackernews.io/proof-of-work/${latestOpportunityId}`;
          const latestOpportunityProofOfWorkLinkImage = `https://stackernews.io/images/proof-of-work/${latestOpportunityId}.jpg`;
          const latestOpportunityProofOfWorkLink = `https://stackernews.io/proof-of-work/${latestOpportunityId}`;
          const latestOpportunityProofOfWorkLinkImage = `https://stackernews.io/images/proof-of-work/${latestOpportunityId}.jpg`;
          const latestOpportunity