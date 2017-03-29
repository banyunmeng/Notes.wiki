from datetime import datetime

from datetime import timedelta

datetime.now()-timedelta(days=90)

# datetime
from datetime import datetime

print datetime.fromtimestamp(1346236702)

-> 2012-08-29 11:38:22
============
from datetime import datetime

import time

dt = datetime.fromtimestamp(1346236702)

print time.mktime(dt.timetuple())

->1346236702.0

from datetime import datetime

datetime.now()

->datetime.datetime(2016, 7, 21, 11, 26, 22, 328196)

from datetime import timedelta

datetime.now()-timedelta(days=90)

->datetime.datetime(2016, 4, 22, 11, 29, 13, 634349)

================
string to datetime

d = datetime.datetime.strptime(cutover_time, "%Y-%m-%d %H:%M:%S")

datetime to timestamp

cutover_timestamp = int(mktime(d.timetuple()))


===========
timestamp to date

datetime.datetime.fromtimestamp(
        1234567).strftime('%Y-%m-%d %H:%M:%S')