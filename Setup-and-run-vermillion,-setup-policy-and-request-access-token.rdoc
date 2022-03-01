Steps to setup and run vermillion in local machine.

1) In api-server package, run 
   mvn clean package

2) In authenticator package, run
   mvn clean package

3) In setup package, run
   a) ./install
   b) ./load_sample_data.sh

4) run below command to restart vertx container,
   docker restart vertx


Steps to setup policy by data provider.

1) cd datasetu-ca/provider
2) ./set_policy

Steps to request access token by data consumer.

1) cd datasetu-ca/consumer
2) ./request_token


Note: In real world, discover the resource-Id's required from datasetu.org(catalogue of datasets). These resource-Id's need to be sent as body in both set_policy and request_token. For local machine purpose, you can create dummy resource-id's as per your choice which follows below typical standard structure.

domain / sha1_of_the_consumer's_email_id / resource_Server_name / category_of_dataset / sub_category_of_dataset / ...