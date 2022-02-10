`slot-name: 'staging'`
    `# check`
    `- uses: actions/checkout@v2`
    `- name: 'Check staging deployment is successful'`
      `run: |`
        `echo "Running polling.sh from $GITOHTEAMDIRPATH/resources/polling.sh"`
        `cd "$GITOHTEAMDIRPATH/resources"`
        `# make file runnable`
        `chmod +x "./polling.sh"`
        `./polling.sh "${{ steps.deploy-staging.outputs.webapp-url }}/api/healthcheck/poi" 90`
      `shell: bash`
    `# if successful swap stage to prod`
    `- name: 'Swap web app deployment slots for blue/green'`
      `id: swap-to-prod`
      `run: |`
        `az webapp deployment slot swap -n ${{ env.AZURE_WEBAPP_NAME }} —-slot staging —-target-slot production`
