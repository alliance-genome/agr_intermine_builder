# MouseMine 5.1 Release and Cutover Plan

Date: 2026-12-29

Identifiers are redacted for this public repo. Legend: `<RDS-ENDPOINT>` the InterMine RDS instance, `<AWS-ACCOUNT>` the AGR AWS account, `<ECR-REGISTRY>` that account's ECR registry, `<TG-ARN>` the mousemine target group ARN, `<EGRESS-IP>` the multitenant public IP, `<MT-PRIVATE-IP>` its private IP, `<DOCKER-HOST-IP>` the docker bridge host. The operator holds the real values.

## Assumptions

- Goal: replace 1.x (DB mousemine_rc5, release 1.8) at mousemine.alliancegenome.org with the InterMine 5.x port (DB mousemine_im5_test, port 8088).
- Staged cutover with rollback. 1.x stays running through a 7-day soak, so the flip is reversible by re-registering the target group.
- First open decision: ship mousemine_im5_test as-is, or rebuild a fresh 5.1 from a tagged commit with current MGI data. This decision sets the length of the whole plan.
- All row counts are pg n_live_tup planner estimates, not exact counts. Final sign-off needs real counts.
- Live infra state (target group, container flags, host RAM, solr-dnat, CloudFront behaviors) rests on memory notes 76 to 242 days old. Re-verify before step 1.

## Current state

| Field | 1.x | 5.x |
| --- | --- | --- |
| DB | mousemine_rc5 (289 GB) | mousemine_im5_test |
| Release label | 1.8 | im5-test |
| Port | 8084 (TG target), 8081 self-fetch connector | 8088 |
| Templates | 65 | 65 (1 differs: Publication_MFeature) |
| Search engine | Lucene, on-disk, 6.5 GB bind mount | Solr, shared <DOCKER-HOST-IP>:8983 |
| Container limit | 14 GiB, heap 10g | 4 GiB |
| Target group target | <MT-PRIVATE-IP>:8084 | <MT-PRIVATE-IP>:8088 |

## Database comparison (rc5 vs im5_test)

5.x matches 1.x on the MGI-driven biological classes. After excluding precompute_, bag, osbag_, intermineobject and clob tables, rc5 has 374 tables and im5 has 231. Of 220 shared tables, 189 are identical, including allele, genotype, protein, goannotation, gxdexpression, mrna, strain, htsample, qtl and syntenyblock. Major-class deltas stay below 1% except homologue and ontologyterm.

The raw table counts are 6788 (rc5) vs 233 (im5). That gap is 1.x precompute cache, not data: about 140 string_bag_* tables, temporary_precomp_255043 (19,099,230 rows) and the precompute_ set exist only on rc5. It is a query cache, not biological content.

### Major-class row deltas

| Class | rc5 rows | im5 rows | % delta | Note |
| --- | --- | --- | --- | --- |
| gene | 1,891,576 | 1,888,032 | -0.19 | -3,544 rows. Below 1%. |
| allele | 823,866 | 823,866 | 0 | Identical. |
| protein | 96,431 | 96,431 | 0 | Identical. |
| publication | 453,229 | 455,810 | +0.57 | +2,581 rows. Below 1%. Link table -0.002%. |
| ontologyterm | 82,277 | 87,205 | +5.99 | FLAG. +4,928 rows. 7 added ontology datasets. 1,304 junk stubs. Subclass tables identical (mpterm 14,900, diseaseterm 12,335, anatomyterm 8,078). |
| mrnaexpression | 0 | 0 | 0 | No table of this name. Nearest gxdexpression identical at 2,164,546. |
| genotype | 107,403 | 107,403 | 0 | Identical. |
| homologue | 880,118 | 820,930 | -6.73 | FLAG. -59,188 rows. Panther is the cause (evidencehomologue 781,990 vs 722,802; rc4 compare gave 722,786). 16-row gap unexplained. |
| goannotation | 353,069 | 353,069 | 0 | Identical. |
| otherfeature | 0 | 0 | 0 | No table of this name, no equivalent. |
| sequence | 17,813,789 | 17,809,854 | -0.02 | intermine_sequence. -3,935 rows. Below 1%. sequencefeature +0.27%. |
| chromosome | 3,672 | 3,672 | 0 | Identical. |
| interaction | 200,846 | 200,588 | -0.13 | -258 rows. Below 1%. IntAct and Panther datasets renamed. |
| pathway | 1,845 | 1,845 | 0 | Identical. |
| dataset | 31 | 37 | +19.35 | im5 adds 7 ontology/PSI datasets, drops UniProt keywords. IntAct and Panther renamed. |
| cds | 1,359,739 | 1,848,503 | +35.96 | FLAG. +488,764 rows. mrna identical at 1,345,826. Unexplained. Needs source check. |
| author | 712,603 | 721,593 | +1.26 | FLAG. +8,990 rows. Tracks publication +0.57%. |
| crossreferencesontologyterm | 13,444 | 2,662 | -80.2 | FLAG. -10,782 rows. Ties to the ontologyterm change. |
| exon/transcript/utr/crossreference | 9,787,721 | 9,838,865 | +0.52 | exon +0.52%, transcript -0.01%, utr -0.23%, crossreference -0.88%. |

Six classes exceed 1%: homologue (-6.73%), ontologyterm (+5.99%), cds (+35.96%), author (+1.26%), crossreferencesontologyterm (-80.2%) and dataset (+19.35%). dataset is explained: im5 adds 7 ontology/PSI datasets and drops UniProt keywords. The cds gap of 488,764 rows and the crossreferencesontologyterm drop of 10,782 rows are unexplained and need a source-level check before cutover.

Two baselines appear in this plan. 189 of 220 identical is the rc5 vs im5_test all-table compare run 2026-12-29. 118 of 129 identical is the rc4-era core-class compare from the port memory notes. They are different comparisons and should not be merged.

### One-side-only classes

| Class | Side | Rows |
| --- | --- | --- |
| bioentitiespublications | rc5 | 5,596,603 |
| entitiespublications | im5 | 5,596,485 |
| annotatable | im5 | 21,300,492 |
| ontologyevidence | im5 | 713,704 |
| ontologyevidencepublications | im5 | 713,704 |
| datasetsontology | im5 | 9 |
| organismstrains | im5 | 0 |
| datasetssyntenyblock | im5 | 0 |
| publicationssyntenyblock | im5 | 0 |
| temporary_precomp_255043 | rc5 | 19,099,230 |
| string_bag_* (about 140 tables) | rc5 | 0 |

bioentitiespublications (rc5) maps to entitiespublications (im5) after the Publication.bioEntities to entities rename. annotatable, ontologyevidence and ontologyevidencepublications are new IM5 model tables.

### Vintage caveat

Deltas are not yet interpretable as a vintage difference. dataset.version is empty in both DBs, and the DATASET and DATASOURCE sections list names only, so MGI dump dates are unconfirmed. 189 of 220 shared tables are identical, which points to one MGI dump for the MGI-sourced classes. gene -0.19%, publication +0.57%, interaction -0.13% and sequencefeature +0.27% are small drifts from either a newer dump or the IM5 loaders. The large deltas have other causes: homologue is Panther, ontologyterm is the 7 added datasets, cds is unexplained. Confirm the MGI vintage three ways: compare MGI file dates or checksums in the build logs against rc5 build records, read the datasource and dataset URL/description/licence fields, and compare max(publication.pubmedid) and max(allele.primaryidentifier). Use real counts for sign-off, because n_live_tup is an estimate.

## Model and template parity

Model: 164 classes in 1x, 166 in 5x. No class exists only in 1x. 5x adds Annotatable and OntologyEvidence. BioEntity now extends Annotatable.

Templates: 65 in both, same names, none only in one side. 46 of 65 are byte-identical apart from the 5x-only keys dataTypes and authorized. 19 differ in an exported field: 1 real path rename, 7 with extra OFF-switched constraints in the 5x export, 2 loop-constraint serialization changes, 2 tag additions, 5 rank-only. Counting only semantic differences, 1 of 65 differs: Publication_MFeature, from the Publication.bioEntities to entities rename.

The 64/65 count holds, but the identity shifted since 2026-09-30. Memory and P13 named Term_Ancestors as the one differing template. The 2026-12-29 file diff shows Term_Ancestors identical in definition and Publication_MFeature as the one semantic diff. Term_Ancestors reported "extra OBO relation types" cannot be confirmed from these files and needs a result-level query comparison.

Release-note items from model changes:

- Strain.genome renamed to Strain.features (collection of SequenceFeature, reverse "strain"). Strain.genome is gone in 5x. Saved queries and API clients using Strain.genome break.
- OntologyAnnotation.subject and GOAnnotation.subject change type from BioEntity to Annotatable. Reverse still "ontologyAnnotations".
- Publication.bioEntities renamed to Publication.entities (type BioEntity to Annotatable). Breaks saved queries, bag filters and userprofile references using the old path.
- Organism.taxonId changes type Integer to String. Numeric taxonId = 10090 constraints in saved queries may need review. Organism gains a strains collection.
- Protein.ecNumber removed. Protein.molecularWeight changes Integer to Double.
- BidirectionalPromoterLncRNA moves from the Transcript branch (LncRNA) to the Gene branch (LncRNAGene).
- DataSet gains licence. Ontology and SyntenyBlock gain dataSets. SyntenyBlock gains publications. GOEvidenceCode and OntologyAnnotationEvidenceCode gain url.

## Open items before cutover

Most severe first. Items P1 to P9 block cutover. Require a clean WAR rebuild from a tagged commit. Do not run scripts/hotfix_jsps_mm5x.sh against the cutover WAR.

| ID | Item | Category | Effort | Blocks cutover |
| --- | --- | --- | --- | --- |
| P1 | Merge fix/ontologyannotation-subject to master and tag both repos | code | S | Y |
| P2 | Clean WAR rebuild from the tags, then deploy that WAR | build | M | Y |
| P3 | Data vintage and scope decision: ship im5_test as 1.8 data or rebuild with fresh MGI/ETL | build | L | Y |
| P4 | Explain the Panther homologue shortfall and the other 11 differing classes | build | M | Y |
| P5 | Re-clone and re-migrate the production userprofile at cutover | config | M | Y |
| P6 | Test forgot-password mail through SES | config | S | Y |
| P7 | Set production webapp.baseurl and sitePrefix | config | S | Y |
| P8 | Raise the 5x container memory limit and size the host | config | S | Y |
| P9 | Cutover and rollback runbook (target group, CloudFront, WAF, restart traps) | config | S | Y |
| P10 | Production-named Solr cores | config | S | N |
| P11 | Verify A1 lncRNA SO terms and A3 strain FASTA IDs on the built data | build | S | N |
| P12 | Remove 1,304 junk OntologyTerm stubs | build | S | N |
| P13 | Release notes: Strain.features rename, Term_Ancestors (needs result-level check), query limits | config | S | N |
| P14 | Credential in WAR and stale docs | config | S | N |

P1 detail: the fix branch is 1 commit ahead of master (ee369c6, webconfig-model.xml, +3/-2). mousemine_bio_sources_mgi is master-only, clean, tip acc2cd3. Both repos have 0 tags today. Push both before any build host clones them.

P2 detail: replaces the hotfix-swapped WAR. Build on a fresh clone at the tag with WEBAPP_BASEURL=https://mousemine.alliancegenome.org. Record the sha256 and git sha in the release notes. Smoke test begin.do, service/version, 65 templates, JBrowse and report pages. The deployed WAR was first installed 2026-09-28 (before commit ddf1e47) and patched later by file swap, not rebuild, so it matches no tagged commit.

## Cutover runbook

Twelve steps. Register 8088, flip the mousemine target group, soak 7 days, then stop 1x. The flip is reversible while 1x keeps running.

1. Freeze and record state. Action: record the 5x WAR sha256 and git tag, save docker inspect for both containers, save describe-target-health for TG mousemine (.../targetgroup/mousemine/2cdeae06bfbefd67), run free -g to confirm 15 GiB available. Risk: low. If the WAR does not match a tagged commit, rebuild from source first. Stop if it cannot be reproduced.
2. Decide production Solr core names. Action: cores are mousemine-im5-test-search (12,966,551 docs) and mousemine-im5-test-autocomplete (424,453 docs). Recommended (opinion): rename in place via Solr CoreAdmin RENAME to mousemine-search and mousemine-autocomplete. Confirm core.properties records the new name. Do not restart Solr. Risk: medium. Solr is shared with alliancemine and wormmine. A wrong core name or a Solr restart hits them. Grep solrurl in 5x properties afterwards.
3. Fix 5x properties. Action: set webapp.baseurl=https://mousemine.alliancegenome.org (host only), project.sitePrefix=https://mousemine.alliancegenome.org/mousemine, index.solrurl and autocomplete.solrurl to the step 2 names, and the public release label in place of im5-test. Do not copy the 1x value http://localhost:8081. Risk: medium. Pre-flip, the public name serves 1x, so 5x query.xsd self-fetch reads 1x's copy. A wrong baseurl doubles the path and 302s every query.
4. Recreate 5x with a production memory limit and restart once. Action: recreate mousemine-5x (image intermine-tomcat:agr-5x-runtime) with the limit raised 4 GiB to 8 GiB and -Xmx6g (opinion). Mount the WAR read-only from /home/ec2-user/mine-wars/. Keep --restart unless-stopped and the Solr add-host entries. Test with curl --max-time 20 http://localhost:8088/mousemine/service/version. Confirm 65 templates and a keyword search hit. Risk: medium. Keep 5x under 10 GiB total while 1x runs. 5x has no watchdog, so add a thread-count watch for the self-fetch deadlock.
5. Point 5x at a current production userprofile and resync it. Action: keep 5x on mousemine_im5_userprofile (2,367 MB). Compare row counts for users, bags, queries, templates and tags against mousemine_userprofile (2,865 MB). If they differ, re-clone with pg_dump/pg_restore immediately before the flip. Re-run profile SQL (commit 47381ea: bioEntities to entities). docker restart mousemine-5x after any bag DELETE. Test one real account. Risk: high. Lists saved on 1x after the clone are lost at the flip. Test several accounts.
6. Snapshot 5x to ECR. Action: after steps 3 to 5 validate, docker commit mousemine-5x and push `<ECR-REGISTRY>/agr_mousemine:runtime-5x-<YYYYMMDD-HHMM>` and :runtime-5x. docker commit omits bind mounts, so also store the WAR and properties with their sha256. Confirm the 1x snapshot exists. Risk: low.
7. WAF and CloudFront pre-check with infra. Action: confirm the edge WAF rate rule for /mousemine/service/* mirrors AllianceMine (600 req / 5 min / IP), egress IP <EGRESS-IP> is not blocked (rule 21 tripped on query.xsd on 2026-10-14), no Route53 query health check targets mousemine, /mousemine/service/model* allows GET/HEAD/OPTIONS, and check www.mousemine.org distribution and origin. Risk: medium. If WAF blocks the egress IP, every 5x query fails. A 504 appears over the 120 s cap.
8. Flip the target group to 8088. Action: register <MT-PRIVATE-IP>:8088 in TG mousemine (health check /mousemine/service/version). Wait until healthy. Deregister <MT-PRIVATE-IP>:8084. Leave 1x running. Re-run the step 5 resync just before this step if a re-clone was needed. Risk: medium. During overlap the ALB sends users to either mine, so keep overlap to one health-check cycle. In-flight 1x requests drain over the 300 s deregistration delay.
9. Smoke test through the public name. Action: against https://mousemine.alliancegenome.org/mousemine test service/version, release label, 65 templates, keyword search, query/code URL with no doubled path, one webservice query, BlueGenes model load with the OPTIONS preflight, login and saved list. Scan logs for query.xsd 302/403. Watch heap and threads 30 minutes. Risk: medium. First production traffic on 5x, where a flood deadlock would show.
10. Invalidate CloudFront cache. Action: have infra invalidate /mousemine/service/model*, /mousemine/css/*, /mousemine/js/*, /mousemine/images/*, /mousemine/themes/*, /mousemine/model/images/* and /cdn/* right after the flip. Recheck BlueGenes loads the 5x model. Risk: low. Invalidating before the flip repopulates from 1x.
11. Soak for 7 days. Action: keep 1x running and unchanged. Watch 5xx rate, the 504 alarm, ALB unhealthy-target alarms, heap, threads and Solr latency. docker restart 5x if JDBC pools go stale. After any host reboot, check solr-dnat.service first. Risk: low. 1x holds 14 GiB, host stays at 15 GiB available.
12. Decommission 1x. Action: after sign-off, docker stop mousemine-1x, which frees 14 GiB and raises available RAM from 15 GiB to about 29 GiB. Keep the stopped container, mousemine_rc5, mousemine_userprofile and the Lucene index for a retention period. Do not drop mousemine_rc5 (289 GB) until the owner agrees. Risk: low once the soak is clean.

### Rollback

- Triggers: target unhealthy over 5 minutes, 5xx above the 1x baseline, 504s from the 120 s CloudFront cap, keyword search returning nothing, or a query deadlock.
- Re-register <MT-PRIVATE-IP>:8084 in TG mousemine. 1x is still running, so it goes healthy within the health-check interval times the threshold. Then deregister <MT-PRIVATE-IP>:8088.
- Ask infra to repeat the step 10 invalidation. Cached 5x model (1 h) and css/js (up to 1 day) would otherwise be served over the 1x backend.
- 1x config stays as it was: webapp.baseurl=http://localhost:8081, Lucene index, mousemine_rc5, mousemine_userprofile. Nothing on 1x needs a restart.
- Lists and templates saved on 5x after the flip exist only in mousemine_im5_userprofile and are lost on the public site. Export them before rolling back if they matter.
- Leave 5x running for diagnosis. The Solr rename does not affect 1x, which uses Lucene.
- If 1x was stopped after the soak, docker start mousemine-1x. If removed, recreate from ECR `agr_mousemine:runtime-1x-<ts>` with the Lucene bind mount. Warm keyword search first. If queries return 500, docker restart for stale JDBC pools.
- Reboot during the window: check solr-dnat.service and that the WAR mount is not a tmpfs path.

## Risks

| ID | Risk | Severity | Mitigation |
| --- | --- | --- | --- |
| R1 | Userprofile migration unverified (D6) | high | Load a fresh clone into 5x, confirm superuser templates and a sample of ~7,200 lists resolve. Apply bag-migration traps (osbag_int source, docker restart after DELETE, identifier key, orphan bagids empty). Re-clone at cutover. Keep 1.x profile read-only. |
| R2 | No liveness alerting on mine or target group | high | Add a CloudWatch UnHealthyHostCount alarm on TG mousemine to Slack and SNS intermine-alerts. Deploy the mine-watchdog timer. Set ExitOnOutOfMemoryError and a restart policy. Use /mousemine/service/version, not a query-path health check. |
| R3 | Test-named Solr cores and im5_test DB in production | high | Decide before cutover: rename and reload, or declare these production names and document them. Set a real release string (1.9 or 5.1). Add a note so no one drops the test DB or cores. Drop commands must name the core. |
| R4 | Solr is a single shared dependency, routing lost after reboot | high | Confirm solr-dnat is enabled on boot, rehearse a reboot on a non-prod window. Add a post-restart smoke search. Confirm a core rebuild path from the DB. Add a Solr check to alerting. |
| R5 | Deployed WAR is live-patched, not a tagged build | high | Rebuild WAR and image from a tagged commit of nuin/mousemine-im5, redeploy, re-run compare_mines.py. Record commit and image digest. Snapshot to ECR as `runtime-<version>`. |
| R6 | Forgot-password and SES mail untested (C6) | med | Run a forgot-password for a test account on 5x, confirm delivery and a working reset link. Verify SES sender identity and sandbox status. |
| R7 | webapp.baseurl and sitePrefix point at the internal host | med | Set baseurl=https://mousemine.alliancegenome.org (host only) and sitePrefix with /mousemine. Consider a localhost private connector for the self-fetch. Verify with an API query under load. |
| R8 | Panther homologue count drop (722,786 vs 781,990) | med | Pull a sample of dropped pairs by organism, check non-resolvable IDs vs converter bug. Fix or document as known. Check HDisease and homology templates. |
| R9 | 1,304 junk OntologyTerm stubs from OBO xrefs | med | Filter in the ETL and rebuild the step, or delete by post-load SQL on identifier pattern with no annotations, then re-run create-search-index. Decide before the production index is built. |
| R10 | Data vintage unconfirmed | med | Reconcile from build logs and source file dates. Record each source file date in the release note. If stale vs current MGI, plan a reload before cutover. |
| R11 | Container memory limit 4 GiB for 5x | low | Load test 5x with the scraper query pattern that wedged 1.x. Raise to 8 GiB if RSS climbs. Keep 1.x running for rollback for a week. |
| R12 | Query limits and logging differ from 1.x (D4, D5) | low | Re-set old limits in mousemine.properties (max-time 1e7, max-limit 1e5, minBagTableSize 100). Ask infra to extend the WAF rule to mousemine. Add log4j2 config. Any postprocess re-run uses one step per JVM. |

## Completeness gaps

No go decision exists yet. The following must be checked or decided first. Owners are unassigned.

- CDS, author and ontology cross-reference deltas not investigated. cds +488,764 rows, author +8,990, crossreferencesontologyterm -80.2%, plus the 16-row homologue gap. Owner: TBD.
- Row counts are n_live_tup estimates. The 189 identical and 118/129 identical claims are unconfirmed by exact count. Owner: TBD.
- Data vintage unconfirmed. Run the three vintage checks and record source file dates. Owner: TBD.
- Templates and model not run on both mines. 65-template row-count diff and Term_Ancestors result comparison outstanding. No BlueGenes or API test against the 5x model. Owner: TBD.
- Saved queries, lists and templates not scanned for the renamed paths (Strain.features, Organism.taxonId, OntologyAnnotation.subject, BidirectionalPromoterLncRNA). Orphan bag test not planned. Owner: TBD.
- Deployed WAR not diffed against source. sha256 and git sha unrecorded. Clean rebuild unrehearsed and not run through compare_mines.py. Owner: TBD.
- No load, memory or query-speed test on 5x. Flood test and slowest-template timing outstanding. Owner: TBD.
- Live infra state is stale (76 to 242 days). Re-verify target group, container flags, host RAM, solr-dnat, CloudFront. Send one real forgot-password mail. Owner: TBD.
- No 5x user-data export on rollback. Add a 1x write freeze before the clone and a 5x-to-1x list export. Owner: TBD.
- Solr core rename has no undo and no index backup. Snapshot both cores before RENAME, write the reverse command into the runbook. R3 and P10 disagree on rename vs reindex. Owner: TBD.
- 1x rollback assets unconfirmed. Verify the runtime-1x ECR tag exists and test one recreate. Final mousemine_rc5 snapshot. Plan RDS password rotation before the flip. Owner: TBD.
- No named owner or date for release scope (P3), Panther sign-off, release label, Solr core names, dropping mousemine_rc5, or the soak criteria. Owner: TBD.
- Infra and monitoring work (CloudFront, WAF, ALB, invalidation, WAF rule extension, UnHealthyHostCount alarm, watchdog) has no person or window. Cutover window not set against the Friday 22:00 PT YeastMine build. Owner: TBD.
- Dual-target overlap sequencing undecided. Check WAF, egress IP and www.mousemine.org origin with infra before the window. Owner: TBD.

## Recommended order

1. Decide P3 first: ship im5_test as 1.8 data, or rebuild 5.1 with fresh MGI. Assign an owner and date. This sets the length of everything else.
2. Investigate the five flagged classes: cds, crossreferencesontologyterm, homologue (Panther and the 16-row gap), ontologyterm, author. Get per-class owner sign-off (P4).
3. Confirm the data vintage three ways and record source dates in the release note (R10).
4. Merge fix/ontologyannotation-subject, tag both repos, push (P1).
5. Rebuild the WAR from the tag with the public baseurl, record the sha256, smoke test on a spare port, re-run compare_mines.py (P2, R5).
6. Validate with exact counts, run all 65 templates on both mines, scan userprofile for renamed paths.
7. Fix 5x properties, rename Solr cores, raise the 5x memory limit, load test, test SES mail (P6, P7, P8, P10).
8. Add the UnHealthyHostCount alarm and the watchdog. Book the cutover window with infra outside the Friday 22:00 PT YeastMine build (R2).
9. Snapshot both containers to ECR. Confirm the runtime-1x tag and test a recreate.
10. Re-clone the userprofile at cutover, flip the target group, smoke test, invalidate CloudFront, soak 7 days, then stop 1x.
