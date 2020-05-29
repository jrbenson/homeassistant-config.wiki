Install Shinobi the "Ninja Way".

Replaced default MYSQL with MariaDB. Not sure if necessary, but if done must disable apparmor for /usr/sbin/mysql or else it will interfere with install and cause timeout 15 minutes after every system restart.

To address speed issues with streaming recorded videos can run this script:
```bash
#!/usr/bin/env bash

if [ -v $1 ]; then
  echo "Usage: $0 <directory> <time_offset>" > /dev/stderr
  echo "Example: $0 /mnt/data0/videos/9OfHSkowps/un8O6R2ebF 15" > /dev/stderr
  exit 2
fi

if [ -v $2 ]; then
  OFFSET=$2
else
  OFFSET=30
fi

DIR=$1

for FILE in `find $DIR -cmin -$OFFSET -type f -name "*.mp4" -printf "%p\n" | sort -r | tail -n +2`; do
  NEWFILE=`echo "$FILE" | sed 's/.mp4/_NEW.mp4/g'`
  /usr/bin/ffmpeg -i "$FILE"  -vcodec copy -acodec copy -movflags faststart "$NEWFILE"
  touch -r $FILE $NEWFILE
  mv $NEWFILE $FILE
done

exit 0
```

And the script needs to run every 15 minutes to keep up with the video segment saving, via crontab:
```
01,16,31,46 * * * * /opt/shinobi_ffmpeg_faststart.sh /mnt/data0/videos/9OfHSkowps/un8O6R2ebF 15 > /dev/null 2>&1
```