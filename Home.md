### Diff reports manual

1. Create diff
2. Create stripes for scan and master

```
## HOST: BIGFOOT
cd ${BFHOME}
mkdir -p storage/${MASTER}/stripes storage/${SCAN}/stripes  

ffmpeg -i ${PATH_TO_MASTER_MOV} -segment_time 10 -vf "scale=120:68:force_original_aspect_ratio=decrease,pad=120:68:(ow-iw)/2:(oh-ih)/2,tile=10x24" storage/${MASTER}/stripes/out%03d.jpg

ffmpeg -i ${PATH_TO_SCAN_MOV} -segment_time 10 -vf "scale=120:68:force_original_aspect_ratio=decrease,pad=120:68:(ow-iw)/2:(oh-ih)/2,tile=10x24" storage/${SCAN}/stripes/out%03d.jpg
```

3. Copy files to diff reports folder

```
## HOST KOTE
cd /storage/home/abush/bigfoot/
mkdir -p ${PROJECT_NAME}/storage ${PROJECT_NAME}/mrestore-projects
rsync -av ${BIGFOOT_HOST}/${BFHOME}/storage/${MASTER} ${PROJECT_NAME}/storage/${MASTER}
rsync -av ${BIGFOOT_HOST}/${BFHOME}/storage/${SCAN} ${PROJECT_NAME}/storage/${SCAN}
rsync -av ${BIGFOOT_HOST}/${BFHOME}/mrestore-projects/${PROJECT_ID} ${PROJECT_NAME}/mrestore-projects/${PROJECT_ID}
```
Folder structure:
```
/storage/home/abush/bigfoot/project_1:
project_1
- storage
-- master
-- scan
- mrestore-projects
-- project_1
```

4. GOTO diffReports sources
```
cd /storage/home/abush/bigfoot/diffReports
```
5. Change .env file
```
# vim .env
PROJECT_STORAGE='/storage/home/abush/bigfoot/project_1/storage'
MRESTORE_PROJECTS='/storage/home/abush/bigfoot/project_1/mrestore-projects'
BUNDLE_PATH='dist'
REPORTS_PATH='/storage/home/abush/bigfoot/reports'
```
6. Run generator
```
npm run bundle -- --projectId ${PROJECT_ID} --comparedMov ${SCAN}
```
7. Download reports from `/storage/home/abush/bigfoot/reports/${PROJECT_ID}`
