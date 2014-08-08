# Gobby Dedicated Server

The [libinfinity](https://github.com/gobby/libinfinity) package, which is the library the core functionality of Gobby is based on, includes a dedicated Gobby server, which is called _infinoted_. It is included in the Windows installer at the [Download](../Download) page, and available in all major Linux distributions.

The instructions below target version 0.6 of the infinoted server, which is somewhat different from previous versions due to the introduced plugin infrastructure. For previous versions, please consult the old [trac page](http://gobby.0x539.de/trac/wiki/Infinote/Infinoted). To find out which version you are using, see whether your executable binary is called `infinoted-0.5` or `infinoted-0.6`.

## Configuration

The infinoted server reads its configuration from a configuration file. The configuration file is searched at in the following directories, in order:

* `/etc/xdg/infinoted.conf`
* `$HOME/.config/infinoted.conf`

If there exist valid files at more than one locations, then settings in a file further down the list overwrite the corresponding option from a previously loaded file. On Windows, the location for the configuration files are

* %APPDATA%/infinoted.conf

The location of the configuration file can also be overridden with the `--config-file` command-line parameter. The format of the configuration file is known as [GKeyFile](http://library.gnome.org/devel/glib/unstable/glib-Key-value-file-parser.html#glib-Key-value-file-parser.description) format, which is very similar to `.ini` files on Windows. The main program options must be given in the `[infinoted]` group. All these options can also be overriden by command line argument with the same name. The following settings are recognized by infinoted:

* *log-file*: If set, write the server log to the given file, in addition to stderr.
* *key-file*: Specifies the path to the private key of the server for TLS.
* *certificate-file*: Specifies the path to the server certificate. Can be the same as `key-file` if the key and certificate are present in the same file.
* *certificate-chain*: If the certificate file does not contain the chain to the root CA certificate, then this option can be used to specify another file that contains the rest of the certificate chain.
* *port*: The TCP port number to listen on for incoming connections. The default is port 6523.
* *security-policy*: This setting can take one of the three values _no-tls_, _allow-tls_ or _require-tls_. If _no-tls_ is used, the `key-file`, `certificate-file`, and `certificate-chain` options are ignored and the server accepts only unsecured connections. If `allow-tls` or `require-tls` are used, then `key-file` and `certificate-file` must be set to point to the certificate to use for secure connections. While `allow-tls` still allows clients to make an unsecure connection, the `require-tls` option enforces the use of Transport Layer Security (TLS) for all connections. If TLS is enabled, infinoted automatically uses Perfect Forward Secrecy (PFS) as well. See the section _Secure Connections_ below for more details on how to set up infinoted for secure connections.
* *root-directory*: Points to a directory in which the infinoted server stores the directory tree. The directory is created if it does not exist. When the server is stopped, it makes sure that all documents are stored in this directory, so that when it is started again all data is available in the same state in which it was when the server was shut down. The format in which the files are saved is a custom XML format which not only stores the plain document text but also which user wrote what parts of the text. The default value is `$HOME/.infinote`.
* *plugins*: A semicolon-separated list of additional plugins to load. The infinoted package ships with a number of additional plugins, and it also supports third-party plugins which enhance the server functionality. The plugin infrastructure is discussed the section _Plugin Infrastructure_ below in more detail. The default value is `note-text`, which loads one plugin called _note-text_ that is responsible for handling text documents. When this value is changed to load additional plugins, the _note-text_ plugin should always be included in the list of plugins.

Below is an example of a simple infinoted configuration file.

    [infinoted]
    key-file=/home/ck/infinoted-key.pem
    certificate-file=/home/ck/infinoted-cert.pem
    security-policy=require-tls

## Command Line Parameters

## Secure Connections

## Plugin Infrastructure

TODO: Put a link here to a page describing how to set up client certificate authentication.

## Available Plugins

TODO: Put a link here to the description of how to develop plugins.