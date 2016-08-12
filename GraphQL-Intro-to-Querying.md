## Queries
    `query GithubUserRepos ($userName: String!, $showAvatar: Boolean!) {
      github {
        user(username: $userName){
          id
          company_name: company # alias for frontend if you need a certain name
          avatar_url @include(if: $showAvatar)
          repos{
            ...RepoInfo
          }
        }
      }
    }
    query facebookQuery{
      github{
        repo(ownerUsername: "facebook", name: "graphql"){
          ...RepoInfo
        }
      }
    }
    
    # mutations for crud operations
    
    # subscriptions

    # fragments

    fragment RepoInfo on GithubRepo {
      name
      commits{
        message
      }
    }`
  
### Querying Variables
    `{
      "userName": "devmatto",
	    "showAvatar": true
    }`


