# paper-flexible-mapelites
Software artifacts related to an improvement of the MapElites optimization algorithm dealing with the **structure of the archive holding solutions**.

It allows you to reproduce the experimental results presented in the paper, including all reported figures.



## How to reproduce the experiments

### Requirements
- JDK 25
- Maven 
- Git
- JGEA 2.8.2 (*not yet available in stable version, use the snapshot*)

#### Getting and building JGEA
You can obtain the executable artifact `jgea.jar` (the only artifact you need) in this way:
```bash
git clone --branch develop https://github.com/ericmedvet/jgea.git
cd jgea
mvn clean package -U
```

### Running the experiments
For all the commands above, adjust `-nt` (number of threads instantiated for the experiment) and `-nr` (number of concurrent evolutionary runs) based on your settings.

Moreover, possibly change the command to accommodate the location of your `jgea.jar`.

#### OneMax
```bash
java -jar ../jgea.jar \
  -nt 10 -nr 4 -v \
  -f exp-descriptions/onemax.txt \
  --expHeadLines \
    '$nOfEvals = 1000' \
    '$seeds = [1:1:3]'
```

#### Symbolic regression
```bash
java -jar ../jgea.jar \
  -nt 10 -nr 4 -v \
  -f exp-descriptions/sr.txt \
  --expHeadLines \
    '$nOfEvals = 1000' \
    '$seeds = [1:1:3]'
```

#### 2D navigation
```bash
java -jar ../jgea.jar \
  -nt 10 -nr 4 -v \
  -f exp-descriptions/navigation.txt \
  --expHeadLines \
    '$nOfEvals = 1000' \
    '$seeds = [1:1:3]'
```
