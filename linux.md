grep -Ril "text-to-find-here" /

lsof -ti:5901
lsof -ti:5901 | xargs kill -9
ps -all