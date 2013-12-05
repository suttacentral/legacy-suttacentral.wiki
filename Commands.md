## Deployment

To deploy changes to [staging](http://staging.suttacentral.net/):

    make deploy-staging

To deploy changes to [production](http://suttacentral.net/):

    make deploy-production

If there are only minor changes, you can run the following command which should minimize server downtime:

    make quickest-deploy-production

## Fonts

To sync fonts from the production server to your local development box:

    make sync-production-fonts
