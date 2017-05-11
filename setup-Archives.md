
Edit lines where necessary.

# DB:
    
     git clone http://github.com/r888888888/archives
     bundle install
     cp .env-SAMPLE .env
     .env: configure POSTGRES_DB / POSTGRES_USER.
     configure same db for danbooru in danbooru/.env.local or danbooru/config/database.yml.
     bundle exec rake db:setup
     psql danbooru2_archive    # test that database works

# SQS:

    sign up for aws
    create new sqs queue
    create iam group and assign sqs privs
    create iam user and save access key / secret access key
    .env: configure access key / secret access key.
    foreman start

# test SQS:

    # for Fedora
    sudo dnf install awscli
    
    # for Debian/Ubuntu
    sudo apt-get install awscli

    aws configure            # input access key / secret key
    aws sqs list-queues
    aws sqs send-message --queue-url "$(aws sqs get-queue-url --queue-name devbooru)" --message-body "test message"
    aws sqs receive-message --queue-url "$(aws sqs get-queue-url --queue-name devbooru)"
    configure danbooru/config/danbooru_local_config.rb and danbooru/config/database.yml

# archives/.env config file:

    AMAZON_SQS_REGION=us-east-1
    AMAZON_KEY=redacted
    AMAZON_SECRET=redacted
    SQS_ARCHIVES_URL=https://sqs.us-east-1.amazonaws.com/redacted/devbooru
    POSTGRES_DB=danbooru2_archive
    POSTGRES_USER=danbooru
    RAILS_ENV=development

# danbooru/.env.local config file:

    # These settings take precedence over config/unicorn/unicorn.rb.
    export UNICORN_ROOT=/home/danbooru/src/danbooru
    export UNICORN_TIMEOUT=60
    export UNICORN_LOG=/dev/stdout

    export SECRET_TOKEN=redacted
    export SESSION_SECRET_KEY=redacted

    # These settings take precedence over config/danbooru_local_config.rb.
    export DANBOORU_APP_NAME="Devbooru"
    export DANBOORU_HOSTNAME="devbooru.evazion.ml"
    export DANBOORU_SOURCE_CODE_URL="https://github.com/evazion/danbooru"

    export DANBOORU_IQDBS_AUTH_KEY="redacted"
    export DANBOORU_IQDBS_SERVER="http://127.0.0.1:4567"
    export DANBOORU_AWS_SQS_IQDB_URL="https://sqs.us-east-1.amazonaws.com/redacted/iqdb"

    export DANBOORU_AWS_SQS_ARCHIVES_URL="https://sqs.us-east-1.amazonaws.com/redacted/devbooru"

    export DANBOORU_AWS_ACCESS_KEY_ID="redacted"
    export DANBOORU_AWS_SECRET_ACCESS_KEY="redacted"
    export DANBOORU_AWS_SQS_REGION="us-east-1"

    export GOOGLE_API_JSON_KEY_PATH="$UNICORN_ROOT/.google-key.json"


    # danbooru/.env.development config file:
    export UNICORN_LISTEN=0.0.0.0:3000
    export UNICORN_PROCESSES=1
    export DATABASE_URL="postgresql://localhost/danbooru2?pool=5&timeout=5000"
    export RO_DATABASE_URL="postgresql://localhost/danbooru2"
    export ARCHIVE_DATABASE_URL="postgresql://localhost/danbooru2_archive"

The final step is running

    RUN=1 bundle exec ruby services/sqs_processor.rb --pidfile=tmp/sqs.pid --logfile=stdout

This is the daemon that listens for post update messages from SQS and saves them to the database.