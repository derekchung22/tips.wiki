#Check table locked by account
select * from pg_stat_activity where waiting ='t';
