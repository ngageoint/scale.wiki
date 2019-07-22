NOTE!!!!!!!
============
The next release needs to tell users to transition to use input file meta-data (replacing parse system) and using ingest recipes (replacing trigger system) when these replacement features are added. Also the next release should comment on message changes so admins should pause Scale and flush jobs through before upgrading Scale.
When releasing Scale v6.0.0, we need to include prominently in the release notes that legacy jobs (legacy interface in their job type revision) will not be able to be queued (they will be ignored).

Seed Job Support
===========
Scale now has support for Seed-compliant jobs. [Seed](https://github.com/ngageoint/seed) is a standard designed to encapsulate batch jobs within Docker containers. Seed allows for a Dockerized job to specify its inputs, outputs, resource requirements, etc. and enables easy and fast deployment with a Seed-compatible job framework (such as Scale). Legacy job types are now considered deprecated. After upgrading to Scale v5.6.0, users should transition all of their jobs to be Seed-compliant. In Scale v6.0.0, all support for legacy job types will be removed.

Dependencies
============
- DC/OS 1.10+
- Docker 1.13+
- ElasticSearch 2.4
- PostgreSQL 9.4+, PostGIS 2.0+
- Message Broker (RabbitMQ 3.6 or Amazon Web Services SQS)
- Vault 0.6.2+ (only if not using DC/OS Enterprise for secrets storage)

Future Deprecated (Do NOT include in release notes)
===================================================
N/A

Breaking Changes
================
The v5 REST API has been deprecated and replaced by the v6 REST API. See the REST API documentation for all of the details on the v6 REST API. The following list details some of the major changes from v5 to v6:

- The /v5/jobs/executions/, /v5/job-executions/ and /v5/job-executions/{id}/ APIs are deprecated and have been replaced by /v6/jobs/{job-id}/executions/ and /v6/jobs/{job-id}/executions/{exe-num}/.
- The /v5/recipes/{id}/ API has been replaced by a v6 version. The new v6 version has a different response: the "inputs" section is removed, the "data" section is renamed to "input", and the "recipe_type" section will only contain "id", "name", "version", "title", and "description". The /v5/queue/new-recipe/ and /v5/recipes/{id}/reprocess/ APIs are also replaced with new v6 versions with the same changes in the response.
- The /v5/jobs/, /v5/jobs/{id}/, /v5/queue/new-job/, and /v5/queue/requeue-jobs/ APIs have been replaced with new v6 versions.
- The v5 sources, products, and import/export REST APIs have been deprecated. There are no v6 versions of these APIs.
- Deprecated the "reprocess_recipes" message in favor of a create-recipes message ([Issue 1172](https://github.com/ngageoint/scale/issues/1172))

Deprecated
==========
- Legacy job types are now deprecated. Please transition all of your job types to be [Seed-compliant](https://github.com/ngageoint/seed).


Known Issues
============
- Batch is not yet completely functional. This will be corrected by 7.1.0

New Features
============
- 

Enhancements/Updates
====================
- #1697
- #1696
- #1685
- #1672
- #1669
- #1668
- #1667
- #1673
- #1660
- #1659
- #1658
- #1656
- #1649
- #1647
- #1646
- #1645
- #1644
- #1641
- #1639
- #1634
- #1633
- #1631
- #1623
- #1617
- #1613
- #1611
- #1608
- #1604
- #1599
- #1591
- #1590
- #1589
- #1583
- #1581
- #1571
- #1570
- #1568
- #1567
- #1551
- #1547
- #1541
- #1540
- #1538
- #1537
- #1536
- #1533
- #1531
- #1528
- #1527
- #1526
- #1525
- #1520
- #1516
- #1511
- #1508
- #1503
- #1500-02
- #1493
- #1492
- #1483
- #1482
- #1468
- #1445
- #1391
- #1377
- #1335
- #1322
- #1317
- #1306
- #1297
- #1296
- #1282
- #1270
- #1181
- #1155
- #1149
- #1055
- #1042
- #1032
- #682
- #588
- #406
- #280
- #21


Bug Fixes
=========
- #1720
- #1709
- #1706
- #1705
- #1701
- #1695
- #1693
- #1691
- #1689
- #1688
- #1684
- #1682
- #1666
- #1654
- #1650
- #1648
- #1642
- #1640
- #1638
- #1636
- #1628
- #1626
- #1624
- #1620
- #1615
- #1601
- #1600
- #1598
- #1595
- #1594
- #1593
- #1586
- #1580
- #1574
- #1572
- #1566
- #1565
- #1564
- #1562
- #1559
- #1555
- #1554
- #1552
- #1548
- #1545
- #1542
- #1524
- #1518
- #1479
- #1438
- #1102

Database Migrations
===================
These are relatively quick database changes applied using [Django migrations](https://docs.djangoproject.com/en/1.11/topics/migrations/) to alter tables, constraints, indexes, etc. The migrations are applied during the start up of the Scale scheduler.
- Related to v5:
- The ___ of the job type execution fields were removed.

Database Updates
================
These are long running database changes related to actual data row updates that run in the background in a Scale system task. These updates are performed while Scale is running so they don't increase down time when deploying a new Scale version.
- N/A