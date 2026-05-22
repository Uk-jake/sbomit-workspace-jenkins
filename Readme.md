# Jenkins Build Environment & Witness Attestation

## Environment Setup

### Java 21 (Eclipse Temurin)

```bash
# Add Adoptium GPG key and repository
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public \
  | gpg --dearmor \
  | sudo tee /etc/apt/trusted.gpg.d/adoptium.gpg > /dev/null

echo "deb https://packages.adoptium.net/artifactory/deb $(lsb_release -sc) main" \
  | sudo tee /etc/apt/sources.list.d/adoptium.list

sudo apt-get update
sudo apt-get install -y temurin-21-jdk
```

### Maven 3.9.6

```bash
MAVEN_VERSION=3.9.6
wget https://archive.apache.org/dist/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz -P /tmp

sudo tar xzf /tmp/apache-maven-${MAVEN_VERSION}-bin.tar.gz -C /opt
sudo ln -s /opt/apache-maven-${MAVEN_VERSION} /opt/maven

echo 'export MAVEN_HOME=/opt/maven
export PATH=$MAVEN_HOME/bin:$PATH' | sudo tee /etc/profile.d/maven.sh

source /etc/profile.d/maven.sh
```

### Node.js + Yarn

```bash
# NodeSource repository (24.x LTS)
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs

# Enable Corepack for Yarn (per CONTRIBUTING.md)
sudo corepack enable
```

---

## Generating Attestations

### Run 1 — Basic trace

```bash
sudo witness run \
  --step jenkins-maven-build \
  --trace \
  --ebpf \
  --signer-file-key-path ~/sbomit-workspace/witness-signing-key.pem \
  -o ~/sbomit-workspace/jenkins-build.attestation.json \
  -- /opt/maven/bin/mvn -am -pl war \
     -DskipTests \
     clean install
```

### Run 2 — With explicit attestors + POM path

```bash
sudo witness run \
  --step jenkins-maven-build-v2 \
  --trace \
  --ebpf \
  --signer-file-key-path ~/sbomit-workspace/witness-signing-key.pem \
  -o ~/sbomit-workspace/jenkins-build-v2.attestation.json \
  -a "maven,environment,git" \
  --attestor-maven-pom-path /home/jake/sbomit-workspace/jenkins/war/pom.xml \
  -- /opt/maven/bin/mvn -am -pl war \
     -DskipTests \
     clean install
```

**Difference:** Run 2 explicitly enables `maven`, `environment`, and `git` attestors and points to the `pom.xml` directly.