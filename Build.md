## Java

Druid uses Java 8. Other products have newer dependencies. On the Mac, use `jenv` and `brew` to manage. See [this post](https://stackoverflow.com/questions/26252591/mac-os-x-and-multiple-java-versions).

``bash
brew install jenv
brew tap adoptopenjdk/openjdk
brew install --cask adoptopenjdk8
jenv add /Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home
```

## Build Scripts

```bash
mvn clean package -Pskip-static-checks -Pskip-tests -Dmaven.javadoc.skip=true -T1.0C
```

Note that, if the Java version is not 8 (is, say, 11), the above build will appear to work, but no `tar.gz` file is produced.

Or

```bash
# Druid aliases
alias druid-quick="mvn -T 8 -DskipTests -Dforbiddenapis.skip=true -Dcheckstyle.skip=true -Dpmd.skip=true -Dmaven.javadoc.skip=true -Danimal.sniffer.skip=true -Denforcer.skip=true -Dspotbugs.skip=true clean install"
```

## Standalone Launch

See the [documentation](https://druid.apache.org/docs/latest/tutorials/index.html#requirements).

Create a directory for the Druid install, say `~/bin`.

```bash
export DRUID_DEV=<path to druid>
export BIN_DIR=~/bin
export DRUID_VER=0.23.0-SNAPSHOT
export DRUID_HOME=~/bin/apache-druid-${DRUID_VER}
mkdir ~/bin
cd ~/bin
tar -xzf $DRUID_DEV/distribution/target/apache-druid-${DRUID_VER}-bin.tar.gz
cd $DRUID_HOME
```

Note: if using Juypter, it turns out that Juypter's default port (8888) is the same as Druid's default port. Change one of them. For Jupyter:

```bash
jupyter notebook -port 9000
```

Launch locally:

```bash
cd $DRUID_HOME
./bin/start-micro-quickstart
```

Visit the UI: https://localhost:8888

Seems that this version includes the needed ZK and database.

## Launch with Eclipse