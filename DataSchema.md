PostgreSQL  

pk | int | primary key | auto increment  
areaid | varchar(32) | NOT NULL  
mac | bigint | NOT NULL  
leadmac | bigint | NULL  
startts | bigint | NOT NULL  
endts | bigint  | NULL  

SQL:  
CREATE TABLE cluster_results(  
   pk SERIAL PRIMARY KEY  NOT NULL,  
   areaid    CHAR(32) NOT NULL,  
   mac       BIGINT NOT NULL,  
   leadmac   BIGINT NULL,  
   startts   BIGINT NOT NULL,  
   endts   BIGINT NOT NULL  
);