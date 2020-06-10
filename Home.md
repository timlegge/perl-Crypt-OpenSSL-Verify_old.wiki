Welcome to the perl-Crypt-OpenSSL-Verify wiki!

WIP - Ignore

Verify API

Backward compatible
---------------------
my $ret=Crypt::OpenSSL::VerifyX509->new('t/cacert.pem');

$ret->verify(X509);

The callback in this case should likely process the original error codes and ignore them unless there is a compelling reason to change

New API
---------
New allows additional options in a hash:

$v = Crypt::OpenSSL::Verify->new(
    't/cacert.pem',
    {
        CApath   => '/etc/ssl/certs'
        noCAfile => 0,
        strict_certs = 1, Default Absolutely no errors are overridden
    }
);






