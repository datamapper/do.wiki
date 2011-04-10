## A MySQL driver for DataObjects.

[README](http://github.com/datamapper/do/blob/master/do_mysql/README.markdown)

## Connecting with SSL

In order to connect to a server with SSL, the DataMapper setup must be given an `:ssl` option containing a hash of ssl information.  For example, let's say you had the following connection:

```ruby
DataMapper.setup(:default, 
  :adapter  => 'mysql', 
  :user     => 'user-ssl', 
  :password => 'password', 
  :host     => 'secure.science.org', 
  :database => 'experiments')
```

The only thing required to connect to the server is to add the hash of ssl configuration:

```ruby
DataMapper.setup(:default, 
  :adapter  => 'mysql', 
  :user     => 'user-ssl', 
  :password => 'password', 
  :host     => 'secure.science.org', 
  :database => 'experiments',
  :ssl => { 
    :ssl_ca      => '/etc/mysql/ssl/ca-cert.pem', 
    :client_key  => '/etc/mysql/ssl/client-key.pem',
    :client_cert => '/etc/mysql/ssl/client-cert.pem'}
  )
)
```

Note:  the `:ssl_ca`, `:client_key`, and `:client_cert` are all required.  Optionally, two other hash parameters are also avaliable: `:ca_path` and `:cipher`.