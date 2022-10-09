This article documents some discovery of how to copy a custom build of OpenSSH 1.1.1 from one Docker build stage to another. From the looks of the [`make install` log](https://github.com/blitterated/chruby-dde/blob/master/install-logs/make-install-openssl-1.1.1.txt), and how rubies are [built against OpenSSL 1.1.1's install directory](https://github.com/blitterated/chruby-dde/blob/master/Dockerfile#L43-L44), everything appears to get installed to `/opt/openssl-1.1.1q/`.

This implies a simple lift and shift of `/opt/openssl-1.1.1q/`. Just to be sure, let's take a deeper look.

## Which log lines in the install log do not reference `/opt/openssl-1.1.1q`?

```sh
cat make-install-openssl-1.1.1.txt | grep -v /opt/openssl-1.1.1q
```

Not too many lines are found, so that's nice.

```text
make depend && make _build_libs
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Nothing to be done for '_build_libs'.
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
*** Installing runtime libraries
*** Installing development files
make depend && make _build_engines
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Nothing to be done for '_build_engines'.
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
*** Installing engines
make depend && make _build_programs
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
make[1]: Entering directory '/tmp/openssl-1.1.1q'
make[1]: Nothing to be done for '_build_programs'.
make[1]: Leaving directory '/tmp/openssl-1.1.1q'
*** Installing runtime programs
*** Installing manpages
/usr/bin/perl ./util/process_docs.pl \
*** Installing HTML manpages
/usr/bin/perl ./util/process_docs.pl \
```
Those `/usr/bin/perl ./util/process_docs.pl` lines beg the question.

## Are the man pages linked elsewhere?

### `./util/process_docs.pl` options:

First I took a look at the `process_docs.pl` script. It's pretty robust, and has some options that may come in handy later.

| option | description |
| ------------- | ----- |
| `--sourcedir` | Top directory where the source files are found |
| `--destdir`   | Top directory where the resulting files should end up |
| `--type`      | Type of output to produce.  Currently supported are man pages and HTML files |
| `--suffix`    | A suffix added to the extension.  Only valid with `--type=man` |
| `--remove`    | Instead of writing the files, remove them |
| `--dry-run`   | Do not perform any file writing, directory creation, or file removal |
| `--debug`     | Print extra debugging output |

### Look closer in the Make log for `process_docs.pl` call contexts

It looks like the `process_docs.pl` script installs the man pages and HTML docs under `/opt/openssl-1.1.1q/`.

```text
/usr/bin/perl ./util/process_docs.pl \
        "--destdir=/opt/openssl-1.1.1q/share/man" --type=man --suffix=

/usr/bin/perl ./util/process_docs.pl \
        "--destdir=/opt/openssl-1.1.1q/share/doc/openssl/html" --type=html
```

\[[1](https://github.com/blitterated/chruby-dde/blob/master/install-logs/make-install-openssl-1.1.1.txt#L263-L264)\] \[[2](https://github.com/blitterated/chruby-dde/blob/master/install-logs/make-install-openssl-1.1.1.txt#L4249-L4250)\]

### Look at a dry run's debug output

Start a container with a bind mount to the host. We'll probably want to keep those files for a while for research.

```sh
docker run -it --rm -v "$(pwd)/install-logs":/host chruby-dde
```

Change to the untarred installer's directory.

```sh
cd /tmp/openssl-1.1.1q/
```

Run `process_logs.pl` with the same options [as above](#look-closer-in-the-make-log-for-process_docs.pl-call-contexts), but also add the `--debug` and `--dry-run` options.

At first I split the STDOUT and STDERR output, and then I combined them. I didn't find any benefit from combining them, but the command is here for posterity.

```sh
# split logs
/usr/bin/perl ./util/process_docs.pl \
        "--destdir=/opt/openssl-1.1.1q/share/man" --type=man --suffix= \
        --debug --dry-run 1> process_docs.log 2>process_docs.debug

# combined logs
/usr/bin/perl ./util/process_docs.pl \
        "--destdir=/opt/openssl-1.1.1q/share/man" --type=man --suffix= \
        --debug --dry-run 1> process_docs.all 2>&1
```

Take a look at the debug log.

```sh
vim process_docs.debug
```

We can see at the top where the directory passed to `--destdir` gets logged.

```text
    3 DEBUG:   --destdir   = /opt/openssl-1.1.1q/share/man
```

There's a lot of lines to sift through, so let's see if we can find anything related to symlinking files.

```sh
grep -i "link" process_docs.debug | less
```

Right off the bat there's a bunch of lines like these.

```text
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man1/openssl-asn1parse.1 -> asn1parse.1
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man1/openssl-ca.1 -> ca.1
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man1/openssl-ciphers.1 -> ciphers.1
...
```

Let's see how many.

```sh
grep -i "link" process_docs.debug | wc -l
```

```text
3455
```

Ok, that's a lot. Let's see how many are `DEBUG: Linking` lines.

```sh
grep "DEBUG: Linking" process_docs.debug | wc -l
```

```text
3446
```

Cool. Let's see if we can figure out if any of those symlink outside of `/opt/opensll-1.1.1g/`.

### Examining the "DEBUG: Linking" log lines


Let's look at a small sample of these log lines.

```ah
grep "DEBUG: Linking" process_docs.debug | shuf -n 10
```

```text
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/i2d_X509_VAL.3 -> d2i_X509.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/EC_KEY_priv2buf.3 -> EC_KEY_new.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/BIO_get_conn_hostname.3 -> BIO_s_connect.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/ENGINE_set_default_string.3 -> ENGINE_add.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/ENGINE_get_cipher_engine.3 -> ENGINE_add.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/DSA_OpenSSL.3 -> DSA_set_method.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/X509_REQ_new.3 -> X509_dup.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/EC_KEY_get0_group.3 -> EC_KEY_new.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/OSSL_STORE_SEARCH_get0_bytes.3 -> OSSL_STORE_SEARCH.3
DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/EVP_PKEY_CTX_set_rsa_oaep_md.3 -> EVP_PKEY_CTX_ctrl.3
```

We can see that there's a pattern of symlinking a fully qualified file path to, " -> ", a file with no path provided. Maybe we can find out where those are landing.

Let's look at where the "DEBUG: Linking" lines are being logged.

```sh
vim ./util/process_docs.pl
```

A quick search for "DEBUG: Linking" leads us to the following code

```perl
169         foreach (@podfiles) {
170             my $link_file = $_ . $suffix;
171             my $link_path = catfile($output_dir, $link_file);
172             if (! $options{remove}) {
173                 if ($symlink_exists) {
174                     print STDERR "DEBUG: Linking $link_path -> $output_file\n"
175                         if $options{debug};
176                     unless ($options{"dry-run"}) {
177                         symlink $output_file, $link_path;
178                     }
179                 } else {
180                     print STDERR "DEBUG: Copying $output_path to link_path\n"
181                         if $options{debug};
182                     unless ($options{"dry-run"}) {
183                         copy $output_path, $link_path;
184                     }
185                 }
186             } else {
187                 print STDERR "DEBUG: Removing $link_path\n" if $options{debug};
188                 unless ($options{"dry-run"}) {
189                     while (unlink $link_path) {}
190                 }
191             }
192             print "$link_path -> $output_path\n";
193         }
```

We can see the logging statement on line 174 above. `$link_path` is the fully qualified path, and `$output_file` is the relative one.

We can also see that if this wasn't a dry run, the symlink would be created on line 177 with the call to `symlink`. Notice that the arguments are in reverse to the logging statement.

The [syntax of symlink](https://perldoc.perl.org/functions/symlink) is `symlink OLDFILE, NEWFILE`. That means `$output_file` is the old, existing file, and `$link_path` is the new symlink to the old file. It's basically like this:

```perl
symlink "some_old_existing.file", "/this/new/symlink"
```

Since these arguments are reversed in the debug statments, what the log shows is like this:

```text
DEBUG: Linking /this/new/symlink -> some_old_existing.file
```

There's also a non debug related log statement on line 192. Both this logging statement and the debug one on line 174 are the only times `->` appears in log statements in `./util/process_docs.pl`. Both times are in the `foreach` related to symlinking that we've been talking about. That being said, `->` does appear elsewhere in the script, but it's as an object dereferencing operator in the actual code itself.

The non debug logging statement's arguments are in the same order as the debug log statement's arguments. There's one exception though, instead of receiving `$output_file` for the original file, it receives `$output_path`. If we look at a sample of those log lines, we see that both sides are fully qualified.

```sh
grep " -> " process_docs.log | shuf -n 10
```

```text
/opt/openssl-1.1.1q/share/man/man3/BN_mod_sqr.3 -> /opt/openssl-1.1.1q/share/man/man3/BN_add.3
/opt/openssl-1.1.1q/share/man/man3/EVP_sm4_cfb128.3 -> /opt/openssl-1.1.1q/share/man/man3/EVP_sm4_cbc.3
/opt/openssl-1.1.1q/share/man/man3/d2i_NETSCAPE_CERT_SEQUENCE.3 -> /opt/openssl-1.1.1q/share/man/man3/d2i_X509.3
/opt/openssl-1.1.1q/share/man/man3/PKCS12_MAC_DATA_new.3 -> /opt/openssl-1.1.1q/share/man/man3/X509_dup.3
/opt/openssl-1.1.1q/share/man/man3/IMPLEMENT_LHASH_HASH_FN.3 -> /opt/openssl-1.1.1q/share/man/man3/OPENSSL_LH_COMPFUNC.3
/opt/openssl-1.1.1q/share/man/man3/UI_method_set_flusher.3 -> /opt/openssl-1.1.1q/share/man/man3/UI_create_method.3
/opt/openssl-1.1.1q/share/man/man3/X509_STORE_unlock.3 -> /opt/openssl-1.1.1q/share/man/man3/X509_STORE_new.3
/opt/openssl-1.1.1q/share/man/man3/DECLARE_LHASH_OF.3 -> /opt/openssl-1.1.1q/share/man/man3/OPENSSL_LH_COMPFUNC.3
/opt/openssl-1.1.1q/share/man/man3/EVP_PKEY_meth_set_digestsign.3 -> /opt/openssl-1.1.1q/share/man/man3/EVP_PKEY_meth_new.3
/opt/openssl-1.1.1q/share/man/man3/DSA_do_verify.3 -> /opt/openssl-1.1.1q/share/man/man3/DSA_do_sign.3
```

So, where are we? We know that the debug logging and the call to `symlink` only get the name of the original file with no path specified. And yet the normal logging gets a fully qualified path to both. So what's going on here?

Let's look at each of those lines alone, together.

```perl
print STDERR "DEBUG: Linking $link_path -> $output_file\n" if $options{debug};

symlink $output_file, $link_path;

print "$link_path -> $output_path\n";
```

We should consider how the values for `$link_path`, `$output_file`, and `$output_path` are created and assigned.

First up, `$link_path`. Look at the first three lines of the `foreach` for creating symlinks.

```perl
169         foreach (@podfiles) {
170             my $link_file = $_ . $suffix;
171             my $link_path = catfile($output_dir, $link_file);
```

There's quite a bit to tease apart here:

1. A `foreach` loop in Perl without an iterator variable will assign each iteration's value to Perl's default variable, `$_`. This is also known as the topic. See [here](https://perlmaven.com/the-default-variable-of-perl) for more info.
2. `$link_file` takes the value of `$_` and appends to it `$suffix`, which is dependant on whether we're rendering man pages or HTML.
3. `$link_path` is a combination of `$output_dir` and `$link_file`. We haven't seen `$output_dir` yet, so we'll add it to the list to check out.

Next up, `$output_file`, `$output_path`, and `$output_dir`. They're all right next to eachother up near the top of the script.

```perl
103         my $output_dir = catdir($options{destdir}, "man$podinfo{section}");
104         my $output_file = $podname . $suffix;
105         my $output_path = catfile($output_dir, $output_file);
```

1. `$output_dir` is a combination of what was passed into the script via `--destdir` and the second argument, which is based on the current man section being processed.
   * If we take a debug log line:

      ```text
      DEBUG: Linking /opt/openssl-1.1.1q/share/man/man3/i2d_X509_VAL.3 -> d2i_X509.3
      ```

      The first fully qualified path is `$link_path`. We can expand it with the law of substition to the original variables and values.

      ```text
      $link_path =
      $output_dir + $link_file =
      --destdir + man$podinfo{section} + $link_file =
      "/opt/openssl-1.1.1q/share/man" + "/man3/" + "i2d_X509_VAL.3"
      ```

      Refer back to parts of the [Make log](#look-closer-in-the-make-log-for-process_docs.pl-call-contexts) entries to confirm `--destdir`'s value

2. `$output_file` is a combination of `$podname` and `$suffix`. We've seen `$suffix` already. `$podname` is a rabbit hole of Perl's version of man style docs.
3. `$output_path` is `$output_dir` combined with `$output_path`.

Ok, we haven't seen anything new that's reaching outside of `/opt/openssl-1.1.1g/` and creating symlinks. On the other hand, we still haven't answered the question of how `symlink` works when given just a plain filename for the argument which takes the original file, `OLDFILE`.

Turns out, it's more Perl slight of hand. Look at what O'reilly's [ Perl in a Nutshell `symlink` entry](https://www.oreilly.com/library/view/perl-in-a/1565922867/re210.html) has to say.

> Be careful if you supply a relative symbolic link, since itll be interpreted relative to the location of the symbolic link itself, not your current working directory.

It's not 100% clear, but I take it to mean that if the orignal file is given as just a filename to `symlink`, then it will be considered relative to the full path given to `symlink` for the symlink to be created.

If that's the case, then the symlink entries in the normal log, the ones with `->` between fully qualified file names, should all have the same paths. That's natural since both `$link_path` and `$output_path` use `$output_dir`.

BUT, `symlink` uses `$output_file` instead of `$output_dir`, so we can test if `symlink` works the way we think by checking to see if the second fully quailfied filename found in the normal log lines, `$output_path` actually exists.

Use the following refresher below to consider the proposed test above.

```perl
symlink $output_file, $link_path;

print "$link_path -> $output_path\n";

$link_path = catfile($output_dir, $link_file);

$output_file = $podname . $suffix;

$output_path = catfile($output_dir, $output_file);
```

Before we begin testing, let's try to get a control for our experiments. We already know that the `foreach` that creates the symlinks is the only code that has `->` in its log output. Lets use that to generate a naive count of symlink related log lines.

```sh
grep " -> " process_docs.log | wc -l
```

```text
3446
```

For our first test, we're going to validate that the full path of the symlink matches the fullpath of the original file. I'm using `pcregrep` because it makes it easier to work with regexes. In this case, I'm using a back reference, `\1`, to match the path of the original file to that of the symlink, `([\w_\-. /]+?)`.

```sh
pcregrep '^([\w_\-. /]+?)[\w_\-. ]+\s->\s\1[\w_\-. ]+$' process_docs.log | wc -l
```

```text
3446
```

Nice. Part of the hypothesis is confirmed.

Now to test that the original files exist _in the same directory_ as the symlinks that were created. For that we need the second entry from each log line. Remember, the second entry is the fully qualified path to the original file. This path was not given to `symlink`, so the assumption is that `symlink` assumes it's in the same directory as the symlink path given as the second argument to `symlink`.

```sh
pcregrep -o2 '^([\w_\-. /]+?)[\w_\-. ]+\s->\s(\1[\w_\-. ]+)$' process_docs.log \
| xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
| awk '{s+=$1} END {print s}'
```

```text
3446
```

And there we have it. All symlinks are in the same directory as the original files. This means all files and symlinks are under `--destdir`, whose value is `/opt/openssl-1.1.1q/share/man`. 

This means that no symlinks or original files for documentation exist outside of `/opt/openssl-1.1.1g .

### Examining the other, non "DEBUG: Linking" log lines

We can use our original `grep`, and use a second `grep` to filter out the "DEBUG: Linking" lines.

```sh
grep -i "link" process_docs.debug | grep -v "DEBUG: Linking"
```

```text
DEBUG: accumulating pod section text "c_rehash, rehash - Create symbolic links to files named by the hash values"
DEBUG: Reading doc/man3/OPENSSL_Applink.pod
DEBUG: accumulating pod section text "OPENSSL_Applink - glue between OpenSSL BIO and Win32 compiler run-time"
DEBUG: Done reading doc/man3/OPENSSL_Applink.pod
DEBUG: Processing, using "pod2man --name=OPENSSL_APPLINK --section=3 --center=OpenSSL --release=1.1.1q "doc/man3/OPENSSL_Applink.pod""
DEBUG: Writing /opt/openssl-1.1.1q/share/man/man3/OPENSSL_Applink.3
DEBUG: Done writing /opt/openssl-1.1.1q/share/man/man3/OPENSSL_Applink.3
DEBUG: accumulating pod section text "SSL_get_fd, SSL_get_rfd, SSL_get_wfd - get file descriptor linked to an SSL object"
DEBUG: accumulating pod section text "SSL_get_rbio, SSL_get_wbio - get BIO linked to an SSL object"
```

Let's filter out the "Applink" and "SSL_get_" noise.

```sh
grep -i "link" process_docs.debug | grep -v -e "DEBUG: Linking" -e "Applink" -e "SSL_get_"
```

```text
DEBUG: accumulating pod section text "c_rehash, rehash - Create symbolic links to files named by the hash values"
```

I couldn't find "DEBUG: accumulating pod section text" anywhere in `./util/process_docs.pl`, so I did a search of `/tmp/openssl-1.1.1q`. I also had the logs in the same directory. That's what the `grep -v` is there for.

```sh
find . -type f | xargs grep -n "accumulating pod section text" | grep -v "process_docs.*"
```

```text
./util/perl/OpenSSL/Util/Pod.pm:128:        print STDERR "DEBUG: accumulating pod section text \"$_\"\n"
```

Let's look at it in vim.

```sh
vim ./util/perl/OpenSSL/Util/Pod.pm
```

Looks like the `DEBUG` line is in a subroutine called `extract_pod_info`.

```perl
 91 sub extract_pod_info {
...
127         # Collect the section text
128         print STDERR "DEBUG: accumulating pod section text \"$_\"\n"
129             if $defaults{debug};
...
147 }
```

Let's see where it's used in `./util/process_docs.pl`.

```sh
grep -n "extract_pod_info" ./util/process_docs.pl
```

```text
91:        my %podinfo = extract_pod_info($podpath,
```

More context is needed, lets look in vim.

```sh
vim ./util/process_docs.pl
```

It's up towards the top just beneath the two main loops.

```perl
 83 foreach my $section (sort @{$options{section}}) {
 84     my $subdir = "man$section";
 85     my $podsourcedir = catfile($options{sourcedir}, $subdir);
 86     my $podglob = catfile($podsourcedir, "*.pod");
 87
 88     foreach my $podfile (glob $podglob) {
 89         my $podname = basename($podfile, ".pod");
 90         my $podpath = catfile($podfile);
 91         my %podinfo = extract_pod_info($podpath,
 92                                        { debug => $options{debug},
 93                                          section => $section });
 94         my @podfiles = grep { $_ ne $podname } @{$podinfo{names}};
```

This doesn't look like it has anything to do with creating links in this script.

Now that we know that "DEBUG: accumulating pod section text" is what's logged from `extract_pod_info`, let's see how many times it appears in the `DEBUG` log.

```sh
grep "DEBUG: accumulating pod section text" process_docs.debug | wc -l
```

```text
2712
```

Ok. There should be plent of examples for better context.

```sh
grep "DEBUG: accumulating pod section text" process_docs.debug | less -N
```

Looking at the log line that sent us down this path, we can see that "c_rehash" looks like a good candidate for a unique term. Turns out it's only found on two lines in the log. Here they are with a couple of lines above and below for better context.

```text
     62 DEBUG: accumulating pod section text "rand - generate pseudo-random bytes"
     63 DEBUG: accumulating pod section text "Original text by James Westby, contributed under the OpenSSL license."
     64 DEBUG: accumulating pod section text "openssl-c_rehash, openssl-rehash,"
     65 DEBUG: accumulating pod section text "c_rehash, rehash - Create symbolic links to files named by the hash values"
     66 DEBUG: accumulating pod section text "openssl-req,"
     67 DEBUG: accumulating pod section text "req - PKCS#10 certificate request and certificate generating utility"
```

It's pretty plain to see now that "c_rehash, rehash" are utils or functions that "Create symbolic links to files named by the hash values."

These aren't the bots we're looking for.

### Conclusion

Given everything we've seen, I think it's safe to conclude that these docs aren't symlinked to anywhere else in the filesystem outside of `/opt/openssl-1.1.1q/`. That means we'll never be able to use them without doing more work.

## A New Question: Do we need the docs?

OpenSSL 1.1.1 is only istalled for older ruby versions. The current distro already comes with OpenSLL 3.x. I don't think we need the 1.1.1 docs. So can we skip their installaltion?

[GH: Option to Disable Documentation in Configure Script #8170](https://github.com/openssl/openssl/issues/8170#issuecomment-461122307)

Looks like we can.

Let's verify that.

### Look in Makefile for targets using `process_docs.pl`

```sh
vim Makefile
```

Found these with the search term "process_docs".

```make
  499 install_man_docs:
  500         @[ -n "$(INSTALLTOP)" ] || (echo INSTALLTOP should not be empty; exit 1)
  501         @$(ECHO) "*** Installing manpages"
  502         $(PERL) $(SRCDIR)/util/process_docs.pl \
  503                 "--destdir=$(DESTDIR)$(MANDIR)" --type=man --suffix=$(MANSUFFIX)
  504
  505 uninstall_man_docs:
  506         @$(ECHO) "*** Uninstalling manpages"
  507         $(PERL) $(SRCDIR)/util/process_docs.pl \
  508                 "--destdir=$(DESTDIR)$(MANDIR)" --type=man --suffix=$(MANSUFFIX) \
  509                 --remove
  510
  511 install_html_docs:
  512         @[ -n "$(INSTALLTOP)" ] || (echo INSTALLTOP should not be empty; exit 1)
  513         @$(ECHO) "*** Installing HTML manpages"
  514         $(PERL) $(SRCDIR)/util/process_docs.pl \
  515                 "--destdir=$(DESTDIR)$(HTMLDIR)" --type=html
  516
  51e uninstall_html_docs:
  518         @$(ECHO) "*** Uninstalling manpages"
  519         $(PERL) $(SRCDIR)/util/process_docs.pl \
  520                 "--destdir=$(DESTDIR)$(HTMLDIR)" --type=html --remove
```

Let's find where these targets are referenced.

```make
  273 install_docs: install_man_docs install_html_docs
  274
  275 uninstall_docs: uninstall_man_docs uninstall_html_docs
  276         $(RM) -r "$(DESTDIR)$(DOCDIR)"
```

Rinse, repeat.

```make
  226 install: install_sw install_ssldirs install_docs
  227
  228 uninstall: uninstall_docs uninstall_sw
  229
```

There's the `install` target for `make install`. We can replace that in the Dockerfile with the following, and the `install_docs` target will be skipped.

```Dockerfile
RUN make install_sw
RUN make install_ssldirs
```

Here's something crazy. Since creating the man pages and html docs are the last two steps, I wanted to see where they landed in the `make` log.

```sh
grep -n '\*\*\* Installing manpages' make-install-openssl-1.1.1.txt
```

```text
262:*** Installing manpages
```

Man pages start at log line 262. Ok, so it ends when the HTML docs start processing.

```sh
grep -n '\*\*\* Installing HTML manpages' make-install-openssl-1.1.1.txt
```

```text
4248:*** Installing HTML manpages
```

Whoah. So everything thing else `make` did logged from line 1 to line 261. Man pages when from line 262 to 4247. Let's see where the HTML docs finished up.

```sh
wc -l make-install-openssl-1.1.1.txt
```

```text
    8233 make-install-openssl-1.1.1.txt
```

The HTML docs took from line 4248 to 8233. Wow. Cutting out the doc installation should save a lot of time.

| Make target | # of log lines | percentage |
| --- | --- | --- |
| Man Pages | 3,985 | 48.4% |
| HTML Docs | 3,985 | 48.4% |
| Everything Else | 261 | 3.2%|

## How to test OpenSSL 1.1.1 after copying between build stages

Start a container.

```sh
docker run -it --rm chruby-dde
```

Activate a Ruby.

```sh
chruby ruby-2.7.1
```

Check and see that all is well with the OpenSSL gem. This was helpful: [RubyGems Guide: Listing Installed Gems](https://guides.rubygems.org/rubygems-basics/#listing-installed-gems)

```sh
gem list | grep ssl
```

```text
openssl (default: 2.1.2)
```

#### How to quickly test that openssl is working in ruby

Does it load? Need a quick control to see the failure mode.

```sh
ruby -e 'require "foobar"'
```

```text
Traceback ... cannot load such file -- foobar (LoadError)
```

Ok, now let's try requiring OpenSSL.

```sh
ruby -e 'require "openssl"'
```

No error or issue, so the gem loads fine.

Check the OpenSSL version.

```sh
ruby -ropenssl -e 'puts OpenSSL::OPENSSL_VERSION'
```

```text
OpenSSL 1.1.1q  5 Jul 2022
```

That's the correct version.

Now try loading a web page with https. This was handy: [curl-to-ruby](https://jhawthorn.github.io/curl-to-ruby/)

```ruby
require 'net/http'
require 'uri'

uri = URI.parse("https://rubygems.org")
request = Net::HTTP::Get.new(uri)

req_options = {
  use_ssl: uri.scheme == "https",
}

response = Net::HTTP.start(uri.hostname, uri.port, req_options) do |http|
  http.request(request)
end

puts "response code:\n #{response.code}\n\n"
puts "response body:\n #{response.body.lines.first(10).join}\n"
```

Put the above into a file called `test_openssl.rb` and then run it.

```sh
ruby test_openssl.rb
```

```text
response code:
 200

response body:
 <!DOCTYPE html>
<html lang="en">
  <head>
    <title>RubyGems.org | your community gem host</title>
    <meta charset="UTF-8">
    <meta content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=0" name="viewport">
    <meta name="google-site-verification" content="AuesbWQ9MCDMmC1lbDlw25RJzyqWOcDYpuaCjgPxEZY" />
    <link rel="apple-touch-icon" href="/apple-touch-icons/apple-touch-icon.png" />
      <link rel="apple-touch-icon" sizes="57x57" href="/apple-touch-icons/apple-touch-icon-57x57.png" />
      <link rel="apple-touch-icon" sizes="72x72" href="/apple-touch-icons/apple-touch-icon-72x72.png" />
```

Cool. Let's break it to be sure.

```text
ls -l /opt/openssl-1.1.1q/certs
```

```text
lrwxrwxrwx 1 root root 14 Oct  7 19:24 /opt/openssl-1.1.1q/certs -> /etc/ssl/certs
```

Getting rid of the certs symlink should do the trick.

```sh
rm /opt/openssl-1.1.1q/certs
ls -l /opt/openssl-1.1.1q/certs
```

```text
ls: cannot access '/opt/openssl-1.1.1q/certs': No such file or directory
```

Run the test again.

```sh
ruby test_openssl.rb
```

```text
Traceback ... certificate verify failed (unable to get local issuer certificate) (OpenSSL::SSL::SSLError)
```

Cool, it broke as expected. Let's put it all back in order.

```text
ln -s /etc/ssl/certs /opt/openssl-1.1.1q/certs
```

And we're done.









# Things learned and relearned along the way

* [Make the vi/vim text editor show or hide line numbers](https://www.cyberciti.biz/faq/vi-show-line-numbers/#:~:text=Vim%20can%20display%20line%20numbers,at%20the%20%3A%20prompt%20set%20nonumber)

    ```text
    set number
    ```

* [To Display Line Numbers with grep Matches](https://phoenixnap.com/kb/grep-command-linux-unix-examples#ftoc-heading-14)

    ```sh
    grep -n "extract_pod_info" ./util/process_docs.pl:468
    ```

* [Using grep -v on multiple arguments](https://unix.stackexchange.com/a/19473)

    ```sh
    grep -i "link" process_docs.debug | grep -v -e "DEBUG: Linking" -e "Applink" -e "SSL_get_"
    ```

* [using xargs and grep in find command](https://www.linuxquestions.org/questions/linux-newbie-8/using-xargs-and-grep-in-find-command-4175530699/)

    ```sh
    find . -type f | xargs grep -n "accumulating pod section text"
    ```

* [How to randomly sample a subset of a file](https://unix.stackexchange.com/a/108604)

    ```sh
    grep "DEBUG: Linking" process_docs.debug | shuf -n 10
    ```

* How to clone a git repo into a differently named folder

    ```sh
    git clone git@ghblit:blitterated/chruby-dde.wiki.git wiki
    ```

* [How to extract under linux some capturing groups using command line](https://unix.stackexchange.com/a/271657)

    ```sh
    pcregrep '^([\w_\-. /]+?)[\w_\-. ]+\s->\s\1[\w_\-. ]+$' process_docs.log | wc -l
    3446
    ```

* [One liner to check for file exists](https://unix.stackexchange.com/a/474247)

    ```sh
    [ -f "/opt/openssl-1.1.1q/share/man/man3/ENGINE_load_builtin_engines.3" ] && echo 1 || echo 0
    1

    [ -f "/opt/openssl-1.1.1q/share/man/man3/I_love_lamp.5" ] && echo 1 || echo 0
    0
    ```

* [xargs pass value by parameter](https://unix.stackexchange.com/a/91598)

    ```sh
    echo "/opt/openssl-1.1.1q/share/man/man3/ENGINE_load_builtin_engines.3" \
    | xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
    1

    echo "/opt/openssl-1.1.1q/share/man/man3/I_love_lamp.5" \
    | xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
    0
    ```

* [Shell command to sum integers, one per line?](https://stackoverflow.com/a/450821)

    ```sh
    pcregrep -o1 '^(([\w_\-. /]+?)[\w_\-. ]+)\s->\s\2[\w_\-. ]+$' process_docs.log \
    | xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
    | awk '{s+=$1} END {print s}'
    3446
    ```

# Fun with checking the docs and symlinks

This is just here for posterity

```sh
# just a sample for a looksie
grep " -> " process_docs.log | shuf -n 10

# naive count of linking log lines
grep " -> " process_docs.log | wc -l
3446

# back reference count of linking log lines
grep -P '^([\w_\-. /]+?)[\w_\-. ]+\s->\s\1[\w_\-. ]+$' process_docs.log | wc -l
3446

# back reference count of symlink log lines
pcregrep '^([\w_\-. /]+?)[\w_\-. ]+\s->\s\1[\w_\-. ]+$' process_docs.log | wc -l
3446

# only print second file name
pcregrep -o2 '^([\w_\-. /]+?)[\w_\-. ]+\s->\s(\1[\w_\-. ]+)$' process_docs.log | less
pcregrep -o2 '^([\w_\-. /]+?)[\w_\-. ]+\s->\s(\1[\w_\-. ]+)$' process_docs.log | wc -l
3446

# sum the number of second file names that actually exist as files on the system
pcregrep -o2 '^([\w_\-. /]+?)[\w_\-. ]+\s->\s(\1[\w_\-. ]+)$' process_docs.log \
| xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
| awk '{s+=$1} END {print s}'
3446

# positve test
echo "/opt/openssl-1.1.1q/share/man/man3/ENGINE_load_builtin_engines.3" \
| xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
| awk '{s+=$1} END {print s}'
1

# negative test
echo "/opt/openssl-1.1.1q/share/man/man3/I_love_lamp.5" \
| xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
| awk '{s+=$1} END {print s}'
0

# only print first file name (wrong one)
pcregrep -o1 '^(([\w_\-. /]+?)[\w_\-. ]+)\s->\s\2[\w_\-. ]+$' process_docs.log | less
pcregrep -o1 '^(([\w_\-. /]+?)[\w_\-. ]+)\s->\s\2[\w_\-. ]+$' process_docs.log | wc -l
3446

# sum the number of first file names that actually exist as symlinks on the system
pcregrep -o1 '^(([\w_\-. /]+?)[\w_\-. ]+)\s->\s\2[\w_\-. ]+$' process_docs.log \
| xargs -I{} sh -c "[ -f '{}' ] && echo 1 || echo 0" \
| awk '{s+=$1} END {print s}'
```
