## URL Blesta
1. Link to Root Installation of Blesta

    `<?php echo $this->Html->safe(WEBDIR);?>`

2. Link to Admin

    `<?php echo $this->Html->safe($this->admin_uri);?>`
3. Link to Client

    `<?php echo $this->Html->safe($this->client_uri);?>`

    route to services

    `<?php echo $this->Html->safe($this->client_uri . 'services/index/');?>`