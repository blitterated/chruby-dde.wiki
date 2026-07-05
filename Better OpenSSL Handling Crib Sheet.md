# Better OpenSSL Handling Crib Sheet

## TOC

* [Goal](#goal)
* [Ruby OpenSSL support](#ruby-openssl-support)
* [Testing](#testing)
    * [Run a container for testing](#run-a-container)
    * [Buildscript test cases](#buildscript-test-cases)
    * [Test `getopts`](#test-getopts)
    * [Test flattening `bash` array](#test-flatten-bash-array)
    * [Test parsing space delimited string](#test-parse-space-delim)
        * [Success](#test-parse-success)
        * [More success](#test-parse-more-success)
    * [Testing the Dockerfile `bash` script in Heredoc](#testing-dockerfile-heredoc)
    * [Test passing Ruby versions to Dockerfile](#test-passing-ruby-versions)


## Goal {#goal}

The goal is an executable bash script that can take arguments like so:

```sh
build_with_rubies \
bash -xe build-with-log \
./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 2.7.6 \
  -r 3.1.2 \
  -r 3.3.0
```

The script should create a single, space delimited string of versions:

```sh
INSTALL_THESE_RUBY_VERSIONS="2.7.1 2.7.6 3.1.2 3.3.0"
```

And feed that to a `docker build --build-arg`.

--------------------------------------------------------------------------------

[⬆️](#toc)

## ruby openssl support {#ruby-openssl-support}

Ruby OpenSSL support by version according to [The Ruby/OpenSSL History Page](https://ruby.github.io/openssl/History_md.html).

* Version 3.2.0
    * OpenSSL >= 1.0.2 or LibreSSL >= 3.1
* Version 3.2.0
    * OpenSSL 1.0.1 support dropped
    * OpenSSL 3.0 support added. First major version bump from OpenSSL 1.1 and contains incompatible changes that affect Ruby/OpenSSL
* Version 2.2.0
    * Support client certificates with TLS 1.3, and support post-handshake authentication with OpenSSL 1.1.1+
* Version 2.1.3
    * extconf.rb explicitly checks that OpenSSL’s version number is 1.0.1 or newer but also less than 3.0. Ruby/OpenSSL v2.1.x and v2.2.x will not support OpenSSL 3.0 API.
* Version 2.1.0
    * Support for OpenSSL versions before 1.0.1 and LibreSSL versions before 2.5 is removed.
* Version 2.0.0
    * Support for OpenSSL version 0.9.6 and 0.9.7 is completely removed. openssl gem still works with OpenSSL 0.9.8, but users are strongly encouraged to upgrade to at least 1.0.1, as OpenSSL < 1.0.1 will not receive any security fixes from the OpenSSL development team.
    * Supported platforms
        * OpenSSL 1.0.0, 1.0.1, 1.0.2, 1.1.0
        * OpenSSL < 0.9.8 is no longer supported.
    * Add support for OpenSSL 1.1.0.

--------------------------------------------------------------------------------

[⬆️](#toc)

## Testing

### Run a container for testing: {#run-a-container}

```sh
docker run -it --rm \
  --mount type=bind,source="$(pwd)",target="/src" \
  chruby-dde-3.3
```

--------------------------------------------------------------------------------

[⬆️](#toc)

Try out some `bash` array functionality.

``` bash
test_rubies=(2.7.1 2.7.6 3.1.2 3.3.0)
```

```text
λ ~: echo $test_rubies
2.7.1

λ ~: echo $test_rubies[0]
2.7.1[0]

λ ~: echo ${test_rubies[0]}
2.7.1

λ ~: echo ${test_rubies[1]}
2.7.6

λ ~: echo ${test_rubies[2]}
3.1.2

λ ~: echo ${test_rubies[3]}
3.3.0

λ ~: echo ${test_rubies[4]}


λ ~: echo ${test_rubies[*]}
2.7.1 2.7.6 3.1.2 3.3.0

λ ~: echo ${#test_rubies[@]}
4
```

--------------------------------------------------------------------------------

[⬆️](#toc)

### Buildscript test cases {#buildscript-test-cases}

```sh
# Four Ruby versions and an Image Tag
./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 2.7.6 \
  -r 3.1.2 \
  -r 3.3.0

# Two Ruby versions and an Image Tag
./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 3.3.0

# One Ruby version and an Image Tag
./build-with-log \
  -t "chruby_dde_test" \
  -r 3.3.0

# Zero Ruby versions and an Image Tag
./build-with-log \
  -t "chruby_dde_test"

# Zero Ruby versions and no Image Tag
./build-with-log
```

--------------------------------------------------------------------------------

[⬆️](#toc)

### Test `getopts` with multiple uses of the same switch in a single call. {#test-getopts}

```text
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 2.7.6 \
  -r 3.1.2 \
  -r 3.3.0

Number of Ruby versions given:
  4
Versions specified:
  2.7.1 2.7.6 3.1.2 3.3.0
  2.7.1
  2.7.6
  3.1.2
  3.3.0
build logfile: ./build-logs/chruby_dde_test-build-1706502851.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 3.3.0

Number of Ruby versions given:
  2
Versions specified:
  2.7.1 3.3.0
  2.7.1
  3.3.0
build logfile: ./build-logs/chruby_dde_test-build-1706502885.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 3.3.0

Number of Ruby versions given:
  1
Versions specified:
  3.3.0
  3.3.0
build logfile: ./build-logs/chruby_dde_test-build-1706502903.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test"
Number of Ruby versions given:
  0
Versions specified:

build logfile: ./build-logs/chruby_dde_test-build-1706502917.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log
Number of Ruby versions given:
  0
Versions specified:

build logfile: ./build-logs/chruby-dde-build-1706502936.log
```

--------------------------------------------------------------------------------

[⬆️](#toc)

### Test flattening a `bash` array, __*blerg*__!. {#test-flatten-bash-array}

```text
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 fg
[1]  + continued  vim Dockerfile

zsh: suspended  vim Dockerfile
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 2.7.6 \
  -r 3.1.2 \
  -r 3.3.0

Flattened Ruby versions: '2.7.1 2.7.6 3.1.2 3.3.0'
build logfile: ./build-logs/chruby_dde_test-build-1706503537.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 3.3.0

Flattened Ruby versions: '2.7.1 3.3.0'
build logfile: ./build-logs/chruby_dde_test-build-1706503552.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 3.3.0

Flattened Ruby versions: '3.3.0'
build logfile: ./build-logs/chruby_dde_test-build-1706503562.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test"
Flattened Ruby versions: ''
build logfile: ./build-logs/chruby_dde_test-build-1706503575.log
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log
Flattened Ruby versions: ''
build logfile: ./build-logs/chruby-dde-build-1706503589.log
```

--------------------------------------------------------------------------------

[⬆️](#toc)

### Test parsing a space-delimited string of versions and detecting need for OpenSSL 1.x. {#test-parse-space-delim}


I hate `bash`.

```text
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log \
  -t "chruby_dde_test" \
  -r 2.7.1 \
  -r 2.7.6 \
  -r 3.1.2 \
  -r 3.3.0

Number of supplied Ruby versions:
  4
Versions specified:
  2.7.1 2.7.6 3.1.2 3.3.0
OpenSSL 1.x needed?:
++ is_openssl_1_needed '"2.7.1"'
++ version='"2.7.1"'
++ is_needed=no
++ [[ "2.7.1" < 3.2.0 ]]
++ is_needed=yes
++ echo yes
+ is_needed=yes
+ set +xe
  2.7.1: yes
++ is_openssl_1_needed '"2.7.6"'
++ version='"2.7.6"'
++ is_needed=no
++ [[ "2.7.6" < 3.2.0 ]]
++ is_needed=yes
++ echo yes
+ is_needed=yes
+ set +xe
  2.7.6: yes
++ is_openssl_1_needed '"3.1.2"'
++ version='"3.1.2"'
++ is_needed=no
++ [[ "3.1.2" < 3.2.0 ]]
++ is_needed=yes
++ echo yes
+ is_needed=yes
+ set +xe
  3.1.2: yes
++ is_openssl_1_needed '"3.3.0"'
++ version='"3.3.0"'
++ is_needed=no
++ [[ "3.3.0" < 3.2.0 ]]
++ is_needed=yes
++ echo yes
+ is_needed=yes
+ set +xe
  3.3.0: yes
USES_OPENSSL_1: "yes"
```

<a name="test-parse-success">Tested successfully this with after fixing quoting issue:</a>

```sh
test_is_openssl_1_needed () {
  echo -e "\ntest_is_openssl_1_needed()\n----------------------------------------"
  #set -xe
  #IFS=' ' read -ra fake_versions <<< $(echo {2..3}.{0..4}.{0..3})
  IFS=' ' read -ra fake_versions <<< $(echo 3.1.{0..9} 3.2.{0..9} 3.3.0)
  for version in "${fake_versions[@]}"; do
    is_needed="$(is_openssl_1_needed ${version})"
    echo "  ${version} needs OpenSSL 1.x: ${is_needed}"
  done
  #set +xe
}
test_is_openssl_1_needed
```

```text
blitterated|master *:~/Development/src/blitterated/chruby-dde/src 🍄 ./build-with-log

test_is_openssl_1_needed()
----------------------------------------
  3.1.0 needs OpenSSL 1.x: yes
  3.1.1 needs OpenSSL 1.x: yes
  3.1.2 needs OpenSSL 1.x: yes
  3.1.3 needs OpenSSL 1.x: yes
  3.1.4 needs OpenSSL 1.x: yes
  3.1.5 needs OpenSSL 1.x: yes
  3.1.6 needs OpenSSL 1.x: yes
  3.1.7 needs OpenSSL 1.x: yes
  3.1.8 needs OpenSSL 1.x: yes
  3.1.9 needs OpenSSL 1.x: yes
  3.2.0 needs OpenSSL 1.x: no
  3.2.1 needs OpenSSL 1.x: no
  3.2.2 needs OpenSSL 1.x: no
  3.2.3 needs OpenSSL 1.x: no
  3.2.4 needs OpenSSL 1.x: no
  3.2.5 needs OpenSSL 1.x: no
  3.2.6 needs OpenSSL 1.x: no
  3.2.7 needs OpenSSL 1.x: no
  3.2.8 needs OpenSSL 1.x: no
  3.2.9 needs OpenSSL 1.x: no
  3.3.0 needs OpenSSL 1.x: no
```

--------------------------------------------------------------------------------

[⬆️](#toc)

## Testing the Dockerfile `bash` script in Heredoc {#testing-dockerfile-heredoc}
```sh
tag=test_passing_arrays_with_bash

# Delete test image if it already exists
if [ -z "$(docker image inspect $tag 2>&1 1>/dev/null)" ]; then
  docker rmi $tag
fi

TEST_RUBY_VERSIONS="2.7.1 2.7.6 3.1.2 3.3.0"
#TEST_RUBY_VERSIONS="3.3.0"

docker build \
  --no-cache \
  --progress=plain \
  -t "${tag}" \
  --build-arg RUBY_VERSIONS="${TEST_RUBY_VERSIONS}" \
-<<"EOB"
# syntax=docker/dockerfile:1

ARG RUBY_VERSIONS

FROM ubuntu
ARG RUBY_VERSIONS

RUN echo "RUBY_VERSIONS: ${RUBY_VERSIONS}"

RUN <<"EOT" bash
  supplied_ruby_versions=($RUBY_VERSIONS)
  echo "supplied_ruby_versions: ${supplied_ruby_versions[*]}"
  for version in "${supplied_ruby_versions[@]}"; do
    echo "Ruby version passed into Dockerfile: ${version}"
  done
EOT
EOB
```

Why are my shell sessions just dying because of the above?

I really fucking HATE `bash`.

`set -xe` by itself is triggering it.

Stupid Heredocs were failing because the end tags weren't quoted. Ugh. I hate `bash`.

<a name="test-parse-more-success">Finally got passing results with both discrete files and the Heredocs above. Here's the Heredoc result:</a>


```text
bash-5.2$ tag=test_passing_arrays_with_bash

# Delete test image if it already exists
if [ -z "$(docker image inspect $tag 2>&1 1>/dev/null)" ]; then
  docker rmi $tag
fi

TEST_RUBY_VERSIONS="2.7.1 2.7.6 3.1.2 3.3.0"
#TEST_RUBY_VERSIONS="3.3.0"

docker build \
  --no-cache \
  --progress=plain \
  -t "${tag}" \
  --build-arg RUBY_VERSIONS="${TEST_RUBY_VERSIONS}" \
-<<"EOB"
# syntax=docker/dockerfile:1

ARG RUBY_VERSIONS

FROM ubuntu
ARG RUBY_VERSIONS

RUN echo "RUBY_VERSIONS: ${RUBY_VERSIONS}"

RUN <<"EOT" bash
  supplied_ruby_versions=($RUBY_VERSIONS)
  echo "supplied_ruby_versions: ${supplied_ruby_versions[*]}"
  for version in "${supplied_ruby_versions[@]}"; do
    echo "Ruby version passed into Dockerfile: ${version}"
  done
EOT
EOB
Untagged: test_passing_arrays_with_bash:latest
Deleted: sha256:1b726934165145c5b0b7259b39947927b6f1ea63773a8b51f593876093d65e20
#0 building with "desktop-linux" instance using docker driver

#1 [internal] load .dockerignore
#1 transferring context: 2B done
#1 DONE 0.0s

#2 [internal] load build definition from Dockerfile
#2 transferring dockerfile: 406B done
#2 DONE 0.0s

#3 resolve image config for docker.io/docker/dockerfile:1
#3 DONE 0.4s

#4 docker-image://docker.io/docker/dockerfile:1@sha256:ac85f380a63b13dfcefa89046420e1781752bab202122f8f50032edf31be0021
#4 CACHED

#5 [internal] load metadata for docker.io/library/ubuntu:latest
#5 DONE 0.0s

#6 [1/3] FROM docker.io/library/ubuntu:latest
#6 CACHED

#7 [2/3] RUN echo "RUBY_VERSIONS: 2.7.1 2.7.6 3.1.2 3.3.0"
#7 0.216 RUBY_VERSIONS: 2.7.1 2.7.6 3.1.2 3.3.0
#7 DONE 0.2s

#8 [3/3] RUN <<"EOT" bash
#8 0.305 supplied_ruby_versions: 2.7.1 2.7.6 3.1.2 3.3.0
#8 0.305 Ruby version passed into Dockerfile: 2.7.1
#8 0.305 Ruby version passed into Dockerfile: 2.7.6
#8 0.305 Ruby version passed into Dockerfile: 3.1.2
#8 0.305 Ruby version passed into Dockerfile: 3.3.0
#8 DONE 0.3s

#9 exporting to image
#9 exporting layers done
#9 writing image sha256:69ab2bd9265bdac034481c177ce2e8f93df31dfe263ff150cbe2906228b75200 done
#9 naming to docker.io/library/test_passing_arrays_with_bash done
#9 DONE 0.0s
```


--------------------------------------------------------------------------------
    
[⬆️](#toc)

### Test passing Ruby versions to Dockerfile {#test-passing-ruby-versions}

```sh
set -xev
fname="test_build_ruby_versions"
cat <<"EOF" >> $fname && chmod +x $fname
#!/bin/bash

tag=test_passing_ruby_versions

if [ -z "$(docker image inspect $tag 2>&1 1>/dev/null)" ]; then
  docker rmi $tag
fi

TEST_RUBY_VERSIONS="2.7.1 2.7.6 3.1.2 3.3.0"
#TEST_RUBY_VERSIONS="3.3.0"

docker build \
  --no-cache \
  --progress=plain \
  -t "${tag}" \
  --build-arg RUBY_VERSIONS="${TEST_RUBY_VERSIONS}" \
  --build-arg USES_OPENSSL_1="yes" \
  .
EOF

./test_build_ruby_versions
```

