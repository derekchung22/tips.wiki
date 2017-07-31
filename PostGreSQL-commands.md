## Check table locked by account<br>
select * from pg_stat_activity where waiting ='t';
