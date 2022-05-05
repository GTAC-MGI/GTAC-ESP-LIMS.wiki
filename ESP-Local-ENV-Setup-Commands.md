\\\ Download esp docker image:

https://l7- esp.nyc3.digitaloceanspaces.com/271522716bb3471f29aea26258100e24/release/ansible_0.0.5.t ar.gz 

docker load -i ansible_0.0.5.tar.gz

git clone git@bitbucket.org:lab7io/washu_gtac.git

cd washu_gtac

python3.7 -m venv .env

source .env/bin/activate

make init

\\\ comment out: branch_or_tag, uncomment download_link

open -e setup.cfg

\\\ edit to dev-content

open -e roles/dev.yml

make esp

\##### Terminal output when make esp is run:

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current

                                 Dload  Upload   Total   Spent    Left  Speed

100  499M  100  499M    0     0  2721k      0  0:03:07  0:03:07 --:--:-- 6139k

if [ ! -z $(echo ) ]; then \
cd app/esp; \
python3 -m pip install -r client/requirements.txt; \
python3 -m pip install -r client/tests/requirements.txt; \
fi;

\####

\\\ start VM

vagrant up

\\\ setting up esp client

cd app

tar zxvf esp-bundle.tar.gz
tar zxvf espclient.tar.gz

cd espclient-2.4.1

\\\ edit requirements.txt to update:
\\\ pandas <1.3.0
\\\ markupsafe==2.0.1

open -e requirements.txt 

pip install -r requirements.txt

cd .. && pip install espclient.tar.gz