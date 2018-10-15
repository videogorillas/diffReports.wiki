### Diff reports manual

1. Create diff
2. Create stripes for scan and master

```
cd ${BFHOME}
mkdir -p storage/${MASTER}/stripes storage/${SCAN}/stripes  

ffmpeg -i ${PATH_TO_MASTER_MOV} -segment_time 10 -vf "scale=120:68:force_original_aspect_ratio=decrease,pad=120:68:(ow-iw)/2:(oh-ih)/2,tile=10x24" storage/${MASTER}/stripes/out%03d.jpg

ffmpeg -i ${PATH_TO_SCAN_MOV} -segment_time 10 -vf "scale=120:68:force_original_aspect_ratio=decrease,pad=120:68:(ow-iw)/2:(oh-ih)/2,tile=10x24" storage/${SCAN}/stripes/out%03d.jpg
```

3. Copy files to diff reports folder

```
ssh kote.local
cd /storage/home/abush/bigfoot/
mkdir ${PROJECT_NAME}
rsync -av ${BFSTORAGE} ${PROJECT_NAME}/storage
```
