# Scheduling Cron Jobs in Supabase with pg_cron

This document outlines the steps to enable and schedule cron jobs in Supabase using the `pg_cron` extension. By following these steps, you can keep your database active and prevent it from being paused due to inactivity.

## 1. Enable the `pg_cron` Extension

1. **Access the Supabase Dashboard**.
2. **Navigate to** `Database > Extensions`.
3. **Enable the `pg_cron` extension** if it is not already enabled.

## 2. Schedule a Cron Job

### Create a Job to Keep the Database Active

To schedule a job that runs every 5 minutes, use the following SQL command:

```sql
select cron.schedule(
  'keep-db-active',            -- Name of the cron job
  '*/5 * * * *',               -- Run every 5 minutes
  $$                           -- SQL command to run
  create table if not exists temp_table(id serial);
  drop table temp_table;
  $$
);
```


To modify frequency of cron job
```sql 
select cron.alter_job(
  job_id := (select jobid from cron.job where jobname = 'keep-db-active'),
  schedule := '0 10,22 * * *'     -- Run at 10:00 AM and 10:00 PM every day
);
```

To view the cron job run status

```sql
select
  *
from cron.job_run_details
order by start_time desc
limit 10;
```

