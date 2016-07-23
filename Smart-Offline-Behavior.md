#Goals
To outline the ideal behavior for Poly to intelligently handle use both online and offline.

#Requirements
Poly needs to be accessible to users on the go, wherever they may be. That means functioning without access to its servers.

The solution must be as close to financially free as possible, at least for now.

#Behavior
* A user should be able to use Poly to collect data, compose books, phrases, and videos, without access to the server. 
* A user should be able to define documents to save locally, for use without access to the server. 

#State of knowledge
* [Heroku Elasticsearch client Bonsai](https://elements.heroku.com/addons/bonsai#pricing) has funky free tier
* [Elastic Cloud](https://elements.heroku.com/addons/foundelasticsearch#pricing) is very not free (~$800.00/Year)
* [Amazon Elasticsearch Service](https://aws.amazon.com/elasticsearch-service/) provides a generous free tier of 750 hrs per month of a t2.micro.elasticsearch instance and 10GB per month of optional Amazon EBS storage.
* [Pubnub](https://www.pubnub.com/) helps with realtime apps.
* [AWS Cognito](https://aws.amazon.com/cognito/) for offline syncing. (Also look into Elastic Filesystem)
* [Convox](https://convox.com/) for deployment?
* [Docker](https://www.docker.com/) for containerization.
* [React Native](https://facebook.github.io/react-native/) and building a fully native app might be the best solution to providing robust offline support

# Elasticsearch Cost Analysis

| Provider                     | Free Tier | RAM    | Disk   | # documents | # daily requests | expiration |
| ---                          | ---       | ---    | ---    | ---         | ---              | ---        |
| Bonsai                       | Yes       | 125 MB | 125 MB | 10K         | 10 K             | ?          |
| Amazon Elasticsearch Service | Yes       | 1 GB   | 10 GB  | N/A         | N/A              | 12 months / $18 per month after |
| Elastic Cloud                |           |        |        |             |                  |            |