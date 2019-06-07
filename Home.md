### How to deploy gene_knockout_correlation:

1. Build deployment package: `sbt universal:packageZipTarball`

2. Copy `target/universal/gene_knockout_correlation-1.0.0.tgz` to indigo.ncats.io

3. Copy `depmap.gene.correlations.sqlite` database file to indigo.ncats.io

4. Unpack deployment package `gunzip gene_knockout_correlation-1.0.0.tgz` and `tar xf gene_knockout_correlation-1.0.0.tar`

5. Launch server ` nohup ./bin/gene_knockout_correlation -J-Xmx1024m -Dplay.http.secret.key='...' -Dhttp.port=9010`