This tutorial explains how to install PowerDNS with PostgreSQL on Debian.

# Assumptions

* The example domain is `dyn.example.org`
* The server IP is `1.2.3.4` here
* We use `ns.dyn.example.org` for the DNS server of the `dyn.example.org` zone here
* We use `root@example.org` as mail address in the SOA record

# DNS settings

We need the following DNS settings:

| Name         | Type    | Destination          |
|--------------|---------|----------------------|
| dyn          | NS      | ns.dyn.example.org   |
| ns.dyn       | A       | 1.2.3.4              |

# Install

Install the packages:

    sudo apt install pdns-server pdns-backend-pgsql

# Configure

Create the database and load the schema:

    sudo -u postgres createuser -P powerdns
    sudo -u postgres createdb -O powerdns powerdns

    psql -U powerdns -h 127.0.0.1 -d powerdns -a -f /usr/share/doc/pdns-backend-pgsql/schema.pgsql.sql

Then update config file `/etc/powerdns/pdns.conf`:

    launch=gpgsql

    gpgsql-host=127.0.0.1
    gpgsql-port=5432
    gpgsql-dbname=powerdns
    gpgsql-user=powerdns
    gpgsql-password=<password>

Then configure the DNS zone. Put this SQL commands in a file (it assumes that this is the first zone with ID 1):

    -- domain
    INSERT INTO domains (name, type) values ('dyn.example.org', 'NATIVE');

    -- SOA
    INSERT INTO records (domain_id, name, content, type, ttl, prio) VALUES (1, 'dyn.example.org', 'ns.dyn.example.org root.example.org 1 10380 3600 604800 3600', 'SOA', 86400, NULL);

    -- NS + glue
    INSERT INTO records (domain_id, name, content, type, ttl, prio) VALUES (1, 'dyn.example.org', 'ns.dyn.example.org', 'NS', 86400, NULL);
    INSERT INTO records (domain_id, name, content, type, ttl, prio) VALUES (1, 'ns.dyn.example.org', '1.2.3.4', 'A', 86400, NULL);

    -- A for dyn.example.org
    INSERT INTO records (domain_id, name, content, type, ttl, prio) VALUES (1, 'dyn.example.org', '1,2,3,4', 'A', 86400, NULL);

And load it: 

    sudo -u postgres psql -d powerdns -a -f /tmp/zone.sql

# Test

This should return the IP address of the server:

    dig dyn.example.org

And this should return the complete SOA:

    dig SOA dyn.example.org