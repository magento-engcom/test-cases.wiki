1. create directory
2. Add docker-compose.yml file from the relevant [Data Set](https://github.com/magento-engcom/test-cases/wiki/%5BData-Set%5D-Magento-on-ElasticSearch-Docker-Configuration)
3. run `docker-compose up -d`
4. run `docker-compose exec --user=magento2 web relink.sh`.
5. run `docker-compose port web 80`
6. Take the value returned from previous command, i.e. 32771
run `docker-compose exec --user=magento2 web install.sh 32771`
7. run `docker-compose exec --user=magento2 web m2init magento:setup:elasticsearch --db-host=db --db-user=root --db-password=root --db-name=magento2 --elastic-setup=true --elastic-host=elasticsearch --elastic-port=9200`
8. login to backend http://localhost:32771/index.php/admin/admin/dashboard/
```
login: admin
password: admin123
```
9. to run the indexer:
run `docker-compose exec --user=magento2 web magento index:reindex`
