## Queries   
  
Copy and paste this demo code to be used in [Graphiql](http://graphql-swapi.parseapp.com/)    

    query GithubUserRepos ($userName: String!, $showAvatar: Boolean!) {
      github {
        user(username: $userName){
          id
          company_name: company # alias for frontend if you need a certain name
          avatar_url @include(if: $showAvatar)
          repos{
            ...RepoInfo #fragment
          }
        }
      }
    }
    query facebookQuery{
      github{
        repo(ownerUsername: "facebook", name: "graphql"){
          ...RepoInfo #fragment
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
    }
  
### Querying Variables
    {
      "userName": "devmatto",
      "showAvatar": true
    }


