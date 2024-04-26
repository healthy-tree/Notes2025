Docker MySQL
# 实例A
docker run -d --restart=always    --name=mysql_master -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456 -v /etc/localtime:/etc/localtime  mysql:5.7.32  --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci  --log-bin=mysql-bin --server_id=1 --auto_increment_increment=10 --auto_increment_offset=1    --binlog-do-db=test --gtid_mode=on --enforce_gtid_consistency=on

# 实例B
docker run -d --restart=always    --name=mysql_slave -p 3307:3306 -e MYSQL_ROOT_PASSWORD=123456 -v /etc/localtime:/etc/localtime  mysql:5.7.32  --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci  --log-bin=mysql-bin --server_id=2 --auto_increment_increment=10 --auto_increment_offset=2    --binlog-do-db=test --gtid_mode=on --enforce_gtid_consistency=on

CREATE USER slave@'％'IDENTIFIED WITH 'mysql_native_password'  BY 'slave123456';
grant replication slave on *.* to   slave@'％';
flush privileges; 

change master to master_host='172.17.0.2',master_user='salve',master_password='123456',master_port=3306,  MASTER_AUTO_POSITION=1;