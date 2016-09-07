#State of knowledge
* [Heroku Elasticsearch client Bonsai](https://elements.heroku.com/addons/bonsai#pricing) has funky free tier
* [Elastic Cloud](https://elements.heroku.com/addons/foundelasticsearch#pricing) is very not free (~$800.00/Year)
* [Amazon Elasticsearch Service](https://aws.amazon.com/elasticsearch-service/) provides a generous free tier of 750 hrs per month of a t2.micro.elasticsearch instance and 10GB per month of optional Amazon EBS storage.
* [Pubnub](https://www.pubnub.com/) helps with realtime apps.
* [AWS Cognito](https://aws.amazon.com/cognito/) for offline syncing. (Also look into Elastic Filesystem)
* [Convox](https://convox.com/) for deployment?
* [Docker](https://www.docker.com/) for containerization.
* [React Native](https://facebook.github.io/react-native/) and building a fully native app might be the best solution to providing robust offline support

#Other Utilities
Cross-browser testing
* [IE only url screenshots](https://netrenderer.com/index.php)


# Elasticsearch

## Benefits

## Cost Analysis

| Provider                     | Free Tier | RAM    | Disk   | # documents | # daily requests | expiration |
| ---                          | ---       | ---    | ---    | ---         | ---              | ---        |
| Bonsai                       | Yes       | 125 MB | 125 MB | 10K         | 10 K             | ?          |
| Amazon Elasticsearch Service | Yes       | 1 GB   | 10 GB  | N/A         | N/A              | 12 months / $18 per month after |
| Elastic Cloud | No ($67 per month) | 1 GB | 16 GB | N/A | N/A | N/A |