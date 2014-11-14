As most of the conventions in this section relate to naming, it is important to understand how the ids associated with values are structured. An id consists of a name and a set of tags:

* `name`: is intended to be a description of the measurement being collected.
* `tags`: are string key/value pairs to further classify the measurement and allow it to be queried more effectively.

Historically tags have been used to play one of two roles:

* *Dimensions*: dimensions are the primary use and it allows the data to be sliced and diced so it is possible to drill down into the data.
* *Namespace*: similar to packages in Java in this mode it would be used to group related data. This type of usage is currently discouraged. 

## Example

At a high level an id can be thought of as map with string keys and values that has one required key `name`. An example showing cpu usage might look like:

```json
{
  "name":       "snmp.cpuUsage",
  "id":         "user",

  "nf.app":     "foo",
  "nf.cluster": "foo-main",
  "nf.asg":     "foo-main-v001",
  "nf.node":    "i-12345678",
  "nf.region":  "us-west-2",
  "nf.zone":    "us-west-2a",
  "nf.vmtype":  "m1.xlarge",
  "nf.ami":     "ami-12345678"
}
```

So in this example we have a CPU usage metric that can be broken down by where the time was spent such as user, system, idle, etc. In addition there are a number infrastructural dimensions to identify things like the application, machine, and data center. At Netflix the infrastructural dimensions are added automatically when reported and have a common `nf.` prefix. The publishing backend has additional restrictions for this prefix to ensure they have a common meaning across the company.

## Names

The `name` is probably one of the most contentious and varied in actual usage. At Netflix there are a lot of historical metrics where everything was mangled into the name and we have gradually moved to more dimensional structure, so looking at existing code doesn't necessarily indicate best practices. For the recommendations here the primary goal is to structure data in such a way that it is easier to work with in a dimensional time series system like [Atlas](https://github.com/netflix/atlas/wiki).

# checkpoint

## Recommended

### Use camel case

* Used by snmp
* Used by java
* Helps improve consistency

The exception to this rule is where there is an established common case. For example with Amazon regions it is preferred to use us-east-1 rather than usEast1 as it is the more common form.


### Use base units

Spectator makes this the default where possible, but cannot enforce it everywhere. 

## Pitfalls

### Dynamic names

All metrics have a `name` attribute which should describe the measurement being collected. The name should be a constant value. 

### Name mangling

### Really long names

Long names add little value and come with considerable cost.


### Name

Spectator requires at least a "name" for every metric and I try to ensure the name does two things:

1. Describe the measurement, the obvious main purpose of the name.
2. Be meaningful to aggregate using other dimensions.

For the second point, tags are typically used for either dimensions that can be meaningfully aggregated and namespace which are really only meaningful for grouping. The "class" tag added for annotations is a good example of something that is a namespace tag, if you have multiple fields in the class, e.g., queueSize and inputRate, computing an aggregate like sum across them isn't meaningful.

### Tag Values

Keep values short and simple. For urls, viewing in the ui, etc I don't want to have really long names that are difficult to type, require horizontal scrolling, etc. This is most often an issue for the name, I would rather have a simple name that gets to the point something like "atlas.plugin.numMetricsReceived" than "com.netflix.monitoring.atlas.plugin.numMetricsReceived". I find that "${producer/source}.${category}.${name}" is usually enough to quickly filter to my stuff and a particular group as well as achieve the goal of having a meaningful aggregate with a base query that just restricts the name. In this example "com.netflix.monitoring" doesn't add anything useful and in my opinion it hurts other usability to like making it harder to remember and type in, adding clutter in the ui, making the urls longer, etc. Additional levels usually don't add much. I also really dislike repetition in names like some platform metrics "ZoneAwareLoadBalancer_LoadBalancer_atlas_publish_LoadBalancer_ChooseServer".

### Camel Case

Generally try to use camel case for names, mostly because it makes it more similar to java conventions for variable names and snmp has a similar convention. The prefix is kind of like a java package to satisfy the meaningful aggregate with just name and a bias towards brevity. Also for other values that are well established and only use valid characters it is probably better to stick with the common form, e.g., I would prefer "us-east-1" rather than "usEast1" because the first is more useful for directly interacting with Amazon.

### Base Units

Keep measurements in base units where possible. For example I would rather have all timers in seconds, disk sizes should be bytes, or network rates should be bytes/second. The reason is that for my uses this usually means the unit is obvious from the name. It also means the SI prefix shown on the graph images make more sense, e.g. 1k is 1 kilobyte not 1 kilo-megabyte.