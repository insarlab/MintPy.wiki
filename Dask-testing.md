Download data:
wget https://zenodo.org/record/3348372/files/unittestGalapagosSenDT128.tar.xz
tar -xvJf unittestGalapagosSenDT128.tar.xz

wget 'https://github.com/geodesymiami/rsmas_insar/blob/master/samples/unittestGalapagosSenDT128.template' -O unittestGalapagosSenDT128.template'

curl https://github.com/geodesymiami/rsmas_insar/blob/master/samples/unittestGalapagosSenDT128.template > q.template

git archive --remote=ssh://host/pathto/repo.git HEAD README.md
git archive --remote=ssh://github.com/geodesymiami/rsmas_insar.git HEAD README.md