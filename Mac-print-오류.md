서버에서 중단됨 - File "/usr/lib/cups/filter/gziptoany" not available : No such file 발생시

~~~
wget https://github.com/michaelrsweet/rasterview/archive/master.zip
unzip master.zip
cd rasterview-master/
./configure
make
~~~

아래 매시지 발생해서 fltk 설치후 다시 실행
configure: error: Sorry, rasterview requires FLTK 1.1.x or later.

~~~
brew install fltk
./configure
~~~
