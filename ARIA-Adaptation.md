# Adapting a HySDS Cluster for ARIA
For definitions of terminology used, please refer to our [terminology reference](https://github.com/hysds/hysds-framework/wiki/Docs#general-hysds-terminology).

## Prerequisites

- Sign up for an account on the [Copernicus Open Access Hub](https://scihub.copernicus.eu/dhus/#/self-registration). The ARIA adaptation requires access to the API Hub provided by Copernicus to query for Sentinel-1 data availability and to download data using the OData API. Information on registration can be found in their [user guide](https://scihub.copernicus.eu/userguide/1SelfRegistration). Note that once you've created your account, it may take about a week to enable access to the [API Hub](https://scihub.copernicus.eu/twiki/do/view/SciHubWebPortal/APIHubDescription). The credentials you create will be used by your ARIA HySDS cluster so don't register as a normal user with your normal email address. Each account is throttled to 2 concurrent downloads so sharing these credentials with users or another cluster will result in [failed queries and downloads from the API](https://scihub.copernicus.eu/userguide/5APIsAndBatchScripting#Download).
- Sign up for an account on ASF's [Vertex](https://vertex.daac.asf.alaska.edu/#). The ARIA adaptation requires access to ASF's APIs for query and download of Sentinel-1 data. Information on registration can be found at their [Get Started](https://www.asf.alaska.edu/get-data/get-started/) page. You will be required to create an Earthdata Login account to access Vertex. As with your Copernicus account, the credentials you create will be used by your ARIA HySDS cluster so don't register as a normal user with your normal email address.

## Setup HySDS Core

This first step is setting the generic hybrid-cloud science data system (HySDS).
- You should already have [provisioned a HySDS cluster](https://github.com/hysds/hysds-framework/wiki/Installation). Follow documentation from `Installation` through to `Hello Dataset` to verify that your HySDS cluster is functional and correctly configured.

## Setup ARIA Core

This second step sets up the ARIA adaption and configuration.

### Log into `mozart` as the ops user and stop the cluster
```
sds stop all -f
```
### Backup your sds configuration directory `.sds` on `mozart`
```
mv ~/.sds ~/.sds.bak
```
### Export code bucket name and ensure it's correctly set
```
export CODE_BUCKET=$(grep ^CODE_BUCKET ~/.sds.bak/config | awk '{print $2}')
echo $CODE_BUCKET
```
### Download and unpack the templated sds configuration for ARIA adaptation 
```
cd /data
mkdir pkgs
cd pkgs
aws s3 cp s3://${CODE_BUCKET}/sds-config-aria.tbz2 .
tar xvf sds-config-aria.tbz2
mv sds-config-aria ~/.sds
```
### Restore your cluster configuration
```
cp ~/.sds.bak/config ~/.sds/
chmod 600 ~/.sds/config
```
### Copy ARIA adaptation repositories
```
cp -rf ~/.sds/repos/* ~/mozart/ops/
```
### Add configuration for SciHub and URS credentials
```
vi ~/.sds/config
```
and add the following lines below the `VENUE` parameter (replaced with your credential info)
```
# scihub and vertex accounts
SCIHUB_USER: my_scihub_user
SCIHUB_PASSWORD: my_scihub_password
URS_USER: my_urs_user
URS_PASSWORD: my_urs_password
```
### Update cluster
```
sds update all -f
```
### push out ARIA adaptation configuration and repositories
```
fab -f ~/.sds/cluster.py -R factotum,verdi update_aria_packages
```
### ship out code configuration bundles for Autoscaling groups. Updates the verdi configuration to convey which queues verdi workers register to.
```
sds ship
```
### Reset or start cluster
```
sds reset all -f
```

### Can now test accessing the Web UIs
* In AWS console, open up https/443 port for web UIs
* the following commands will give you your web UI URLs
```
echo "figaro: https://$(grep ^MOZART_FQDN ~/.sds/config | awk '{print $2}')/figaro"
echo "tosca: https://$(grep ^GRQ_FQDN ~/.sds/config | awk '{print $2}')/search"
```

### Use sdscli tool to update the following core HySDS packages (container images and job types):
* container-hysds-org_lightweight-jobs:release-20180419
  * mozart
    * job-lw-mozart-retry:release-20180419
    * job-lw-mozart-notify-by-email:release-20180419
    * job-lw-mozart-revoke:release-20180419
    * job-lw-mozart-purge:release-20180419
  * grq
    * job-lw-tosca-wget-product:release-20180419
    * job-lightweight-echo:release-20180419
    * job-lw-tosca-wget-email:release-20180419
    * job-lw-tosca-aws_get:release-20180419
    * job-lw-tosca-wget:release-20180419
    * job-lw-tosca-notify-by-email:release-20180419
* container-hysds-org_spyddder-man:release-20180129
  * grq
    * job-sling-oauth:release-20180129
    * job-sling:release-20180129

#### Update `lightweight-jobs` and `spyddder-man` HySDS core packages
```
cd /data/pkgs
aws s3 cp s3://${CODE_BUCKET}/container-hysds-org_lightweight-jobs:release-20180419.sdspkg.tar .
sds pkg import container-hysds-org_lightweight-jobs\:release-20180419.sdspkg.tar
aws s3 cp s3://${CODE_BUCKET}/container-hysds-org_spyddder-man:release-20180129.sdspkg.tar .
sds pkg import container-hysds-org_spyddder-man\:release-20180129.sdspkg.tar
```

#### Verify job types were installed
```
cont="container-hysds-org_lightweight-jobs:release-20180419"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
cont="container-hysds-org_spyddder-man:release-20180129"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
```

## Setup continuous scraping of Sentinel-1A/1B acquisition metadata from ESA

Cron runs periodically to submit acquisition scraper from ESA.
Acquisition scraper job gets dispatched to verdi compute nodes.
Acquisition scraper jobs runs to query ESA for new S1AB acquisitions, generates an acquisition-S1-IW_SLC dataset to ingest into facetview/tosca.

### Use sdscli tool to update the following core HySDS packages (container images and job types):
* container-aria-hysds_scihub_acquisition_scraper:release-20180129
  * grq
    * job-scrape_apihub-opensearch:release-20180129
    * job-sling_s1_aqc:release-20180129
    * job-sling_s1_aqc_list:release-20180129
    * job-scrape_apihub-stub:release-20180129

#### Install HySDS package
```
cd /data/pkgs
aws s3 cp s3://${CODE_BUCKET}/container-aria-hysds_scihub_acquisition_scraper:release-20180129.sdspkg.tar .
sds pkg import container-aria-hysds_scihub_acquisition_scraper\:release-20180129.sdspkg.tar
```

#### Verify job types were installed
```
cont="container-aria-hysds_scihub_acquisition_scraper:release-20180129"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
```

### Run remote command on `factotum` and manually run submit job for SciHub scraping
```
export FACTOTUM_PVT_IP=$(grep ^FACTOTUM_PVT_IP ~/.sds/config | awk '{print $2}')
export GRQ_PVT_IP=$(grep ^GRQ_PVT_IP ~/.sds/config | awk '{print $2}')
export KEY_FILENAME=$(grep ^KEY_FILENAME ~/.sds/config | awk '{print $2}')
ssh -i $KEY_FILENAME ops@${FACTOTUM_PVT_IP} "source ~/verdi/bin/activate; ~/verdi/ops/scihub_acquisition_scraper/cron.py --tag=release-20180129 opensearch http://${GRQ_PVT_IP}:9200/grq_v1.1_acquisition-s1-iw_slc/acquisition-S1-IW_SLC"
```
Validate job was submitted, ran, and ingests S1 acquisitions using the Resource Management interface (`figaro`) and Dataset FacetView (`tosca`).

Can then click on the Work Dir to see the live WebDAV view of the job
Each acquisition dataset gets published back into faceted search

### Update s3 bucket with static website hosting enabled

### Setup CSS index-style of s3 bucket
```
sds cloud storage ship_style
```

### Setup crontab to submit scraper jobs periodically. Add crontab entry for operational scraping of S1 acquisitions on `factotum` (replace GRQ_PVT_IP for your cluster)
```
################################
# scrapers
################################
# cron job submitter for scrape_apihub jobs for acquisition ingest
# opensearch API provides SLC scenes 3 hours behind UTC
0,20,40 * * * * /home/ops/verdi/bin/python /home/ops/verdi/ops/scihub_acquisition_scraper/cron.py --tag=release-20180129 opensearch http://<GRQ_PVT_IP>:9200/grq_v1.1_acquisition-s1-iw_slc/acquisition-S1-IW_SLC > /home/ops/verdi/log/cron-scrape_apihub_opensearch.log 2>&1
```

## Setup creating AOI, querying, and ingest of Sentinel-1A/1B IW_SLC datasets

### Use sdscli tool to update the following core HySDS packages (container images and job types):
* container-aria-hysds_qquery:release-20171113
  * grq
    * job-sling_acquisition:release-20171113
    * job-qquery:release-20171113
    * job-cron:release-20171113
    * job-qquery_iterate:release-20171113
* container-hysds-org_create_aoi:release-20180306
  * grq
    * job-lw-tosca-AOI_mega_rules:release-20180306
    * job-lw-tosca-AOI_create:release-20180306
    * job-lw-tosca-AOI_pdl_mega_rules:release-20180306
* container-aria-hysds_ariamh:release-20180327
  * grq
    * job-s1-validate-ts:release-20180327
    * job-reprocess-s1-ifg:release-20180327
    * job-s1-validate-ifg:release-20180327
    * job-sciflo-validated-stitcher:release-20180327
    * job-sciflo-s1-ifg:release-20180327
    * job-sciflo-topsapp-slcp:release-20180327
    * job-audit-slcp:release-20180327
    * job-ml-predictor:release-20180327
    * job-ml-feature-extractor:release-20180327
    * job-audit-ifg:release-20180327
    * job-time-series_stitched:release-20180327
    * job-s1-lar:release-20180327
    * job-sciflo-s1-slcp:release-20180327
    * job-sciflo-dense_offset:release-20180327
    * job-sciflo-ifg-stitcher:release-20180327
    * job-sciflo-s1-slcp-mrpe:release-20180327
    * job-sciflo-topsapp-ifg:release-20180327
    * job-spyddder-extract:release-20180327
    * job-time-series:release-20180327

#### Install HySDS packages
```
cd /data/pkgs
aws s3 cp s3://${CODE_BUCKET}/container-aria-hysds_qquery:release-20171113.sdspkg.tar .
sds pkg import container-aria-hysds_qquery\:release-20171113.sdspkg.tar
aws s3 cp s3://${CODE_BUCKET}/container-hysds-org_create_aoi:release-20180306.sdspkg.tar .
sds pkg import container-hysds-org_create_aoi\:release-20180306.sdspkg.tar
aws s3 cp s3://${CODE_BUCKET}/container-aria-hysds_ariamh:release-20180327.sdspkg.tar .
sds pkg import container-aria-hysds_ariamh\:release-20180327.sdspkg.tar
```

#### Verify job types were installed
```
cont="container-aria-hysds_qquery:release-20171113"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
cont="container-hysds-org_create_aoi:release-20180306"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
cont="container-aria-hysds_ariamh:release-20180327"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": [],\"size\":50}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
```

### Create an AOI and submit job for `qquery` and slinging of SLCs
1. Navigate to http://geojson.io and draw a polygon around an AOI (area of interest).
Bug note with http://geojson.io. Do not wrap around as the geojson may be 400+ longitude! 
1. Copy the GeoJSON polygon string from the text window (the contents of the "geometry" parameter).
1. Navigate to FacetView (`tosca`) and click on "On-Demand".
1. Select the "Add AOI" action and enter a tag for the job. Ensure "queue" is "factotum-create_aoi-queue".
1. Fill out the parameters accordingly and paste the copied GeoJSON polygon string into the "coordinates" parameter.
1. Click on "OK" to submit job.
1. On mozart, you can see the new create_AOI job-started
1. Can also check the jobs raw from celery queues
Filter on regex “^(?!celery)”
1. When job is completed, you should see your new AOI in FacetView.
1. Test qquery on ASF endpoint by manually submitting a job
   ```
   export FACTOTUM_PVT_IP=$(grep ^FACTOTUM_PVT_IP ~/.sds/config | awk '{print $2}')
   export KEY_FILENAME=$(grep ^KEY_FILENAME ~/.sds/config | awk '{print $2}')
   ssh -i $KEY_FILENAME ops@${FACTOTUM_PVT_IP} "source ~/verdi/bin/activate; ~/verdi/ops/qquery/qquery/cron.py --tag=release-20171113 --sling_tag=release-20180129 asf"
   ```
   Validate job was submitted and ran using the Resource Management interface (`figaro`) and Dataset FacetView (`tosca`). After the qquery job completes, you should see sling jobs downloading the SLC granules that qquery found on ASF Vertex.
1. Test qquery on SciHub endpoint by manually submitting a job
   ```
   ssh -i $KEY_FILENAME ops@${FACTOTUM_PVT_IP} "source ~/verdi/bin/activate; ~/verdi/ops/qquery/qquery/cron.py --tag=release-20171113 --sling_tag=release-20180129 scihub"
   ```
   Validate job was submitted and ran using the Resource Management interface (`figaro`) and Dataset FacetView (`tosca`). After the qquery job completes, you should see sling jobs downloading the SLC granules that qquery found on SciHub.
1. Add crontab entry for operational qquery and sling of S1 SLCs on `factotum`
   ```
   ################################
   # qquery
   ################################
   15 * * * * /home/ops/verdi/bin/python /home/ops/verdi/ops/qquery/qquery/cron.py --tag=release-20171113 --sling_tag=release-20180129 scihub > /home/ops/verdi/log/qquery-cron-scihub.log 2>&1

   30 * * * * /home/ops/verdi/bin/python /home/ops/verdi/ops/qquery/qquery/cron.py --tag=release-20171113 --sling_tag=release-20180129 asf > /home/ops/verdi/log/qquery-cron-asf.log 2>&1
   ```
1. Back on `mozart`, import trigger rules for data extraction of incoming datasets from qquery and retry of failed sling jobs
   ```
   cd ~/.sds/rules
   sds rules import user_rules.json 
   ```
   Validate `data-extract` rule was imported by clicking on "My Rules" in Dataset FacetView (`tosca`). Validate `retry-sling` rule was imported by clicking on "My Rules" in Mozart Resource Management (`figaro`)
1. Setup [Autoscaling groups](https://github.com/hysds/hysds-framework/wiki/Create-AWS-Autoscaling-Group-for-Verdi#create-aws-autoscaling-group-using-the-sdscli) using `sds` CLI.

## Setup querying and ingest of Sentinel-1 orbit and calibration files

Cron runs periodically to scrape and ingest S1 orbit and calibration files from ESA.

### Use sdscli tool to update the following core HySDS packages (container images and job types):
* container-aria-hysds_s1_qc_ingest:release-20171113
  * grq
    * job-s1_orbit_crawler:release-20171113
    * job-s1_calibration_crawler:release-20171113
    * job-s1_orbit_ingest:release-20171113

#### Install HySDS package
```
cd /data/pkgs
aws s3 cp s3://${CODE_BUCKET}/container-aria-hysds_s1_qc_ingest:release-20171113.sdspkg.tar .
sds pkg import container-aria-hysds_s1_qc_ingest\:release-20171113.sdspkg.tar
```

#### Verify job types were installed
```
cont="container-aria-hysds_s1_qc_ingest:release-20171113"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
```

### Run remote command on `factotum` and manually run submit job for S1 orbit scraping
```
export FACTOTUM_PVT_IP=$(grep ^FACTOTUM_PVT_IP ~/.sds/config | awk '{print $2}')
export GRQ_PVT_IP=$(grep ^GRQ_PVT_IP ~/.sds/config | awk '{print $2}')
export KEY_FILENAME=$(grep ^KEY_FILENAME ~/.sds/config | awk '{print $2}')
ssh -i $KEY_FILENAME ops@${FACTOTUM_PVT_IP} "source ~/verdi/bin/activate; ~/verdi/ops/s1_qc_ingest/cron_crawler.py --type orbit --dataset_version v1.1 --tag release-20171113 http://${GRQ_PVT_IP}:9200"
```
Validate job was submitted, ran, and ingests S1 orbit datasets using the Resource Management interface (`figaro`) and Dataset FacetView (`tosca`).

Can then click on the Work Dir to see the live WebDAV view of the job
Each orbit dataset gets published back into faceted search

### Run remote command on `factotum` and manually run submit job for S1 orbit scraping
```
ssh -i $KEY_FILENAME ops@${FACTOTUM_PVT_IP} "source ~/verdi/bin/activate; ~/verdi/ops/s1_qc_ingest/cron_crawler.py --type calibration --dataset_version v1.1 --tag release-20171113 http://${GRQ_PVT_IP}:9200"
```
Validate job was submitted, ran, and ingests S1 calibration datasets using the Resource Management interface (`figaro`) and Dataset FacetView (`tosca`).

### Setup crontab to submit S1 orbit and calibration scraper jobs periodically (replace GRQ_PVT_IP for your cluster)
```
############################################
# crawl ESA for orbit and calibration files
############################################
0,30 * * * * $HOME/verdi/bin/python $HOME/verdi/ops/s1_qc_ingest/cron_crawler.py --type orbit --dataset_version v1.1 --tag release-20171113 http://<GRQ_PVT_IP>:9200 > $HOME/verdi/log/s1_orbit_cron_crawler.log 2>&1
15,45 * * * * $HOME/verdi/bin/python $HOME/verdi/ops/s1_qc_ingest/cron_crawler.py --type calibration --dataset_version v1.1 --tag release-20171113 http://<GRQ_PVT_IP>:9200 > $HOME/verdi/log/s1_calibration_cron_crawler.log 2>&1
```

## Stage Ancillary Data

### DEMs

DEMs are used by ISCE in the interferogram processing, geolocation and water masking.

* SRTMv3 and NED1 (1 arc-second/30m)/NED13 (1/3 arc-second/10m) DEMs should be staged in the adaptation account's S3 bucket
* SRTMv3 is available at http://e4ftl01.cr.usgs.gov/MEASURES/SRTMGL1.003/2000.02.11
* NED1 and NED13 are available at https://lta.cr.usgs.gov/NED
  * Note that ISCE assumes the SRTM pixel convention thus you'd need to do a conversion of the NED DEMs before using them with ISCE
  * Check the ISCE forum for more information on using NED: http://earthdef.caltech.edu/boards/4/topics/483?r=530 
  * Check the USGS site for more information on NED pixel offsets: http://topochange.cr.usgs.gov/vertical.php
* SRTMSWBD.003 DEMs are used for water masking in the interferogram stitcher and are available at https://lpdaac.usgs.gov/dataset_discovery/measures/measures_products_table/srtmswbd_v003.

## Set up L2 Interferogram processing pipelines

### Use sdscli tool to update the following core HySDS packages (container images and job types):
* container-aria-hysds_ariamh:release-20180327
  * grq
    * job-sciflo-topsapp-slcp:release-20180327
    * job-s1-validate-ts:release-20180327
    * job-reprocess-s1-ifg:release-20180327
    * job-s1-validate-ifg:release-20180327
    * job-sciflo-validated-stitcher:release-20180327
    * job-sciflo-s1-ifg:release-20180327
    * job-audit-slcp:release-20180327
    * job-ml-predictor:release-20180327
    * job-ml-feature-extractor:release-20180327
    * job-audit-ifg:release-20180327

#### Install HySDS package
```
cd /data/pkgs
aws s3 cp s3://${CODE_BUCKET}/container-aria-hysds_ariamh:release-20180327.sdspkg.tar .
sds pkg import container-aria-hysds_ariamh\:release-20180327.sdspkg.tar
```

#### Verify job types were installed
```
cont="container-aria-hysds_ariamh:release-20180327"; curl -s -XPOST 'localhost:9200/job_specs/_search?pretty' -d "{\"query\": {\"term\": {\"container.raw\": \"${cont}\"}},\"fields\": []}" | grep _id | awk 'BEGIN{FS="\""}{print $4}'
```

#### Ingest Phase Unwrapping Quality Predictor
```
cd ~/.sds/files
~/mozart/ops//hysds/scripts/ingest_dataset.py predictor_model-phunw_clfv1.0_datav3.0_featv3.0-ops-train-predictor/ ~/mozart/etc/datasets.json
```

## Set up Earthquake Notifications and Triggers

### USGS NEIC PDL

The [Product Distribution Layer](https://usgs.github.io/pdl/) (PDL) is used to received a continuous feed of global earthquake events. A filter is first applied on [origin events](https://usgs.github.io/pdl/userguide/products/origin.html) to only react to Mw5.9 or greater. Then a displacement estimate is applied to estimate a bounding box of coverage. An urgent response AOI is then automatically created for the ARIA SDS to react to.

