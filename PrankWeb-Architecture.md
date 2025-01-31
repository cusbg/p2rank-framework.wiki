The idea behind the design is to have several components with smaller responsibilities, rather than one big component as in the [original version](https://github.com/jendelel/PrankWebApp).
This should allow us to easily replace any component.
Besides, it decreases the entry barrier for new developers, as it is easier to understand a single component than a whole system.
The following diagram captures the main runtime components.
```mermaid
C4Component

Person(user, "User")

Enterprise_Boundary("prankweb-boundary", "PrankWeb") {

  System_Boundary("executor-p2rank-boundary", "executor-p2rank") {

    Component("conservation/alignment", "Conservation Alignment")

    Component("conservation/hmm", "Conservation HMM")

    Component("executor-p2rank", "Executor-p2rank", "", "Call other using shell.")
    
    Component("p2rank", "P2Rank")

    Component("java-tools", "Java-tools")

    Rel("executor-p2rank", "rabbitmq", "")

  }

  System_Boundary("executor-docking-boundary", "executor-docking") {

    Component("executor-docking", "Executor-docking", "", "Entry-point for the docking tasks.")
    
    Component("docking", "Docking (AutoDock Vina)")

    Rel("executor-docking", "rabbitmq", "")

  }

  System_Boundary("executor-tunnels-boundary", "executor-tunnels") {

    Component("executor-tunnels", "Executor-tunnels", "", "Entry-point for the tunnel tasks (MOLE).")
    
    Component("tunnels", "MOLE 2.5")

    Rel("executor-tunnels", "rabbitmq", "")

  }

  System_Boundary("gateway-boundary", "Gateway") {

    Container("nginx", "NginX", "", "Proxy to other components.")

    Component("frontend", "Frontend", "", "Served as a static file.")
   
    Rel("nginx", "flower", "")
    Rel("nginx", "monitor", "")
    Rel("nginx", "web-server", "")

    Rel_Right("user", "nginx", "")

  }


  Container("flower", "Flower", "", "RabbitMQ monitoring.")

  Component("monitor", "Monitor", "", "Listen for funPDBe messages.")

  Container("rabbitmq", "RabbitMQ", "", "Message broker.")

  Component("web-server", "Web-server")

  Rel("web-server", "rabbitmq", "")

}


Enterprise_Boundary("pdb-boundary")  {
  ContainerDb("pdb", "RCSB PDB")
  Rel("executor-p2rank", "pdb", "")
}


Enterprise_Boundary("alphafold-boundary")  {
  ContainerDb("alphafold", "Alphafold")
  Rel("executor-p2rank", "alphafold", "")
}

UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="3")

```

## Runtime components
* [Conservation](https://github.com/cusbg/prankweb/tree/main/conservation)
  Contain conservation pipelines.
* [Executor-p2rank](https://github.com/cusbg/prankweb/tree/main/executor-p2rank)
  Perform execution of a single prediction task.
  Calls other components using shell.
* [Executor-docking](https://github.com/cusbg/prankweb/tree/main/executor-docking)
  Perform execution of a docking task.
  Calls other components using shell.
* [Executor-tunnels](https://github.com/cusbg/prankweb/tree/main/executor-tunnels)
  Perform execution of a tunnels (MOLE) task.
  Calls other components using shell.
* [Frontend](https://github.com/cusbg/prankweb/tree/main/frontend)
  Web-pages used by gateway.
* [Gateway](https://github.com/cusbg/prankweb/tree/main/gateway)
  Gateway and proxy for HTTP access.
* [Java-tools](https://github.com/cusbg/prankweb/tree/main/java-tools)
  Wrap bio-java, used to produce output for PrankWeb.
* [RabbitMQ](https://github.com/cusbg/prankweb/tree/main/rabbitmq)
  Message broker for Celery.
* [Web-server](https://github.com/cusbg/prankweb/tree/main/web-server)
  API implementation, provide access to data create tasks.

## Integration components
* [Monitor](https://github.com/cusbg/prankweb/tree/main/monitor)
  Listen for FunPDBe messages and notify Google Analytics.
* [Synchronization](https://github.com/cusbg/prankweb/tree/main/synchronization)
  Prepare predictions for FunPDBe. 

## Maintenance components
* [Administration](https://github.com/cusbg/prankweb/tree/main/administration)
  Contains administration and maitenance related scripts.

## Monitoring components
* [Flower](https://github.com/cusbg/prankweb/tree/main/flower)
  Provide overview of RabbitMQ.
* [Grafana](https://github.com/cusbg/prankweb/tree/main/grafana)
  Dashboard for Prometheus.
* [Prometheus](https://github.com/cusbg/prankweb/tree/main/prometheus)
  Collect information from other components, mostly Flower.
