# Assignment #6: Report

**Name:** Omckar Savlani
**Student ID:** 801497440
**Email:** osavlani@charlotte.edu

---

## Seed and day

Seed used for `datagen.py`: 801497440

Your day for query 3: 2026-09-11 (from step 2)

Account used (own account on the free plan, or Learner Lab): own account, free credits

Region used: us-east-2 (US East, Ohio)

---

## The Glue job

The two lines printed by the job on Glue (Run details, Cloudwatch logs, Output logs):

```
trips written: 60000 zone_daily rows: 750
total revenue: 1100857.33
```

![Glue run](screenshots/1_glue_run.png)
![S3 partitions](screenshots/2_s3_partitions.png)

Duration of the run, number of workers, and your estimate of what the run cost (Glue bills
per DPU-hour; a G.1X worker is 1 DPU; look up the current price for `us-east-1`):

The run took 1 minute 19 seconds (Glue 6.0), plus about 8 seconds of start-up before it began. It used 2 workers (G.1X), so 2 DPUs. The price on the AWS Glue pricing page is $0.44 per DPU-hour, billed per second. So 2 * 79 s = 158 seconds = 0.044hours * 0.44 = ~ $0.02.

In the hands-ons you started a Spark cluster with Docker before every job. What did you
have to start or manage here, and what did Glue do for you? Name one thing you give up in
exchange.

Didn't need to start or manage any cluster. I uploaded the script, chose the role, set G.1X workers (num=2) and the two job parameters. Glue created a Spark cluster by itself, ran the script, wrote the Parquet to S3 and shut down by itself. Control and customization is reduced by this approach, there is no master container, and I can't keep it running between jobs like I could with my own docker compose file.

## Catalog and Athena

![Tables](screenshots/3_tables.png)
![Query 3](screenshots/4_athena_q3.png)

Size of `raw/` and size of `processed/` in S3 (Calculate total size):

`raw/`: 3.4 MB, `processed/`: 1.8 MB

The result of each query is in `results/`. One sentence on what each result tells you, and
its Data scanned:

- Query 1: The five zones with the most revenue. Airport is first with 150,256.81 from 5,709 trips (~ 26.3 per trip), while Midtown has more trips but only 99,379.35, so an Airport trip is worth more than a Midtown trip. Data scanned:
- Query 2: Trips and revenue by payment type: card 30,049 trips, app 23,928, cash 6,023. They add up to the 60,000 trips of the job, and to a total revenue of 1,100,857.33. The average fare is almost the same for app and card (18.25 and 18.26) and a bit higher for cash (19.15). Data scanned:
- Query 3: The pickup hour with the most trips in each borough on my day, 2026-09-11 (this is what the query computes, my run returned no rows, see Problems). Data scanned:

The experiment: Data scanned by the sum of fares over all trips, and by the same sum for
your day only. Explain the difference: what did the job do that makes it possible, and how
does Athena use it?

Sum of fares over all trips:
Sum of fares for 2026-09-11 only:

The job wrote trips partitioned by pickup_date, so S3 has one folder per day and the crawler registered them in the Data Catalog as 30 partitions of the table. When the query has WHERE pickup_date = '2026-09-11', Athena gets the list of partitions from the catalog and only reads the files in that one folder, so the second query should scan about 1/30 of what the first one does. Without the filter it has to read all 30 folders. Because the files are Parquet (columnar), in both cases it only reads the fare column.

Athena bills by data scanned. Give two reasons why these queries would cost more on the
original CSV file than on your Parquet tables.

1. CSV is stored row by row as text, so even a query that only needs fare has to read all columns. Parquet is columnar, so Athena reads only the columns the query requires.
2. The CSV is one big file that is not partitioned, so a query for a single day still scans the whole file, and it is also bigger than the Parquet, which is compressed.

## Security

The role used `AmazonS3FullAccess`. Write the IAM policy (JSON) that would give the job only
what it needs: read `raw/`, write `processed/`, in your bucket only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyThisBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:ListBucketMultipartUploads"],
      "Resource": "arn:aws:s3:::ridecity-801497440"
    },
    {
      "Sid": "ReadRaw",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ridecity-801497440/raw/*"
    },
    {
      "Sid": "WriteProcessed",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload"
      ],
      "Resource": "arn:aws:s3:::ridecity-801497440/processed/*"
    }
  ]
}
```


## Cleanup

![Cleanup](screenshots/5_cleanup.png)

What you deleted, in order: Glue job then crawler then tables then database, then empty bucket ridecity, delete bucket, empty glue bucket, delete glue bucket, delete iam ridecity role.

## Problems

Any error you hit on AWS and how you fixed it, or "none":

I didn't notice that I had to note down the query outputs and the Data scanned of each query for the report, and I deleted the resources before I had them. Re-running the queries afterwards gave no output because the tables were gone.
I later realized Athena saves recent query runs but by then the buckets were deleted, so saved results were gone. Looking at the logs I also realized I forgot to replace the placeholder in date 'DD' with my value being the root cause for the error for query 3 and the two round queries that followed.