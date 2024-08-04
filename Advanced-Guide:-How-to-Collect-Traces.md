# Advanced Guide: How to Collect Traces

## System Preparation

To collect traces, set up a microservice with the required system. ClearCausal supports Docker, Docker-Compose, and Kubernetes.

### Installing Dependencies

| Component       | Description                                      |
| --------------- | ------------------------------------------------ |
| docker          | Provides virtualization for Kubernetes           |
| minikube / kind | Runs a lightweight Kubernetes server locally     |
| kubectl         | Controls Kubernetes                              |
| python3         | Runs collection scripts                          |
| tmux            | Enables multi-program simultaneous execution     |
| helm            | Manages Kubernetes clusters                      |
| kube-prometheus | Stores trace data                                |
| Jaeger          | A distributed tracing system                     |

### Running a Kubernetes Cluster

To start a Kubernetes cluster with Minikube or Kind, use the following command (note: requires many CPUs):

```bash
minikube start -p <cluster name> --cpus $(nproc)
```

## Adding Traces to Your Code

To track microservice functions, add tracing using popular frameworks like OpenTelemetry.

### Install Dependencies

Install the OpenTelemetry C SDK and its dependencies by following the instructions in the [OpenTelemetry C SDK repository](https://github.com/open-telemetry/opentelemetry-cpp).

### Initialize OpenTelemetry

Include necessary headers and initialize OpenTelemetry in your code.

```c
#include <opentelemetry/exporters/otlp/otlp_grpc_exporter.h>
#include <opentelemetry/sdk/trace/simple_processor.h>
#include <opentelemetry/sdk/trace/tracer_provider.h>

namespace trace_api = opentelemetry::trace;
namespace trace_sdk = opentelemetry::sdk::trace;
namespace trace_exporter = opentelemetry::exporter::otlp;

void InitOpenTelemetry()
{
    auto exporter = std::make_shared<trace_exporter::OtlpGrpcExporter>();
    auto processor = std::make_shared<trace_sdk::SimpleSpanProcessor>(exporter);
    auto provider = std::make_shared<trace_sdk::TracerProvider>(processor);
    trace_api::Provider::SetTracerProvider(provider);
}

void CleanupOpenTelemetry()
{
    trace_api::Provider::GetTracerProvider()->ForceFlush();
}
```

### Create and Use Spans

Create and use spans in your application.

```c
#include <opentelemetry/trace/provider.h>

namespace trace_api = opentelemetry::trace;

void DoWork()
{
    auto tracer = trace_api::Provider::GetTracerProvider()->GetTracer("example_tracer");
    auto span = tracer->StartSpan("DoWork");

    // Do some work here
    // ...

    span->End();
}

int main()
{
    InitOpenTelemetry();
    DoWork();
    CleanupOpenTelemetry();

    return 0;
}
```

### Configure Jaeger Exporter

To use the Jaeger exporter instead of the OTLP exporter:

```c
#include <opentelemetry/exporters/jaeger/jaeger_exporter.h>

namespace trace_exporter = opentelemetry::exporter::jaeger;

void InitOpenTelemetry()
{
    auto exporter = std::make_shared<trace_exporter::JaegerExporter>();
    auto processor = std::make_shared<trace_sdk::SimpleSpanProcessor>(exporter);
    auto provider = std::make_shared<trace_sdk::TracerProvider>(processor);
    trace_api::Provider::SetTracerProvider(provider);
}
```

### Example

```c
int64_t ComposePostHandler::_ComposeUniqueIdHelper(
    int64_t req_id, const PostType::type post_type,
    const std::map<std::string, std::string> &carrier)
{
    TextMapReader reader(carrier);
    auto parent_span = opentracing::Tracer::Global()->Extract(reader);
    auto span = opentracing::Tracer::Global()->StartSpan(
        "compose_unique_id_client", {opentracing::ChildOf(parent_span->get())});

    std::map<std::string, std::string> writer_text_map;
    TextMapWriter writer(writer_text_map);
    opentracing::Tracer::Global()->Inject(span->context(), writer);
}
```

## Collecting Necessary Traces

ClearCausal requires the following tracing information:

| Information          | Description                                             | Source       |
| -------------------- | ------------------------------------------------------- | ------------ |
| Span Duration        | Duration of a single function's operation time          | Jaeger       |
| CPU                  | CPU percentage of a Pod                                 | Prometheus   |
| FS Ops               | Filesystem operations like `fs_read` and `fs_write`     | Prometheus   |
| Network              | Network traffic                                         | Prometheus   |
| Response Time        | Average response time of requests                       | Locust       |
| Logs                 | Log information                                         | Prometheus   |
| Service Traces       | Traces of each service                                  | Jaeger       |
| Service Dependencies | Dependency graph of microservices                       | Jaeger       |

### Example Scripts

Refer to `run_{experiment}.sh` in the root folder for example scripts.