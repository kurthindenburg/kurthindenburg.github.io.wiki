# Konsole related


  * Phab - https://phabricator.kde.org/project/37/item/view/637/
  * Builds - https://build.kde.org/job/Applications/job/konsole/
  * APIdocs - http://ebn.kde.org/apidocs/apidox-kde-4.x/applications-konsole.html
  * Krazy - http://ebn.kde.org/krazy/reports/kde-4.x/applications/konsole/index.html
  * Docbook -http://ebn.kde.org/sanitizer/reports/kde-4.x/applications/konsole/index.html

1.  Run Xephyr -dpi 96 -size 800x600 :1
2.    Run DISPLAY=:1 kwin_x11
3.  Run DISPLAY=:1 ./konsole
4.  Open edit profile dialog, resize it to minimum allowable size.
5.  Measure the window size.
6.  Close Xephyr.
7.  Run Xephyr -dpi 96 -size WxH :1, where W is the measured window width + 20, and H is anything larger than measured height.
8.   Run DISPLAY=:1 kwin_x11
9.    Run DISPLAY=:1 ./konsole
10.    Open edit profile dialog
