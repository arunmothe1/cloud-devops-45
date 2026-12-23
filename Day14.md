# Amazon CloudFront (CDN)

## 1. What is Amazon CloudFront?
Amazon CloudFront is a highly scalable and globally distributed Content Delivery Network (CDN) service provided by AWS.

It helps deliver website content such as images, videos, HTML, CSS, JavaScript files and API responses to users with low latency and high speed.

CloudFront uses a worldwide network of servers called Edge Locations to deliver content closer to users.

It temporarily stores copies of frequently requested content at these Edge Locations. This process is called Caching.

CloudFront improves website performance, reduces the workload on the original server and helps applications handle large amounts of traffic. Amazon CloudFront

- Service Type – Content Delivery Network
- Service Scope – Global
- Main Purpose – Fast and secure content delivery


### 1.1 What is CDN?
CDN – Content Delivery Network

A CDN is a group of servers located in different geographical locations around the world.

These servers store copies of website content and deliver them to users from locations that provide faster access.

**CDN architecture**

```mermaid
flowchart TD
    O["Origin Server"] -->|Cacheable content| A["Edge Location - Asia"]
    O -->|Cacheable content| B["Edge Location - Europe"]
    O -->|Cacheable content| C["Edge Location - America"]
    A --> U1["Users in Asia"]
    B --> U2["Users in Europe"]
    C --> U3["Users in America"]
```




### 1.2 Why Do We Need CloudFront?
Suppose an application is hosted in the Sydney Region, but users access it from India.

Without CloudFront, requests may need to travel to Sydney every time, resulting in higher network latency.

With CloudFront, cached content can be delivered from an Edge Location closer to the user.

**With and without CloudFront**

```mermaid
flowchart TD
    subgraph W["Without CloudFront"]
      A["User - India"] -->|Long-distance request| B["Origin - Sydney"]
      B -->|Response| A
    end
    subgraph C["With CloudFront - Cache Hit"]
      X["User - India"] --> Y["Nearby Edge Location"]
      Y -->|Cached response| X
      Y -.->|Only when origin needed| Z["Origin - Sydney"]
    end
```




### 1.3 Types of Content Delivered by CloudFront

Static Content
Static content is content that generally remains the same for different users.

Examples
- Images
- Videos
- HTML files
- CSS files
- JavaScript files
- PDF documents
Static content is generally suitable for caching.

Dynamic Content
Dynamic content is generated based on user requests, application logic or database information.

Examples
- User dashboard
- Shopping cart
- Account information
- Live scores
- API responses

CloudFront can also improve the delivery of dynamic content. Personalized content requires careful caching configuration to prevent one user's information from being served to another user.

**Static and dynamic content**

```mermaid
flowchart TD
    C["CloudFront"] --> S["Static content"]
    C --> D["Dynamic content"]
    S --> F["Images, CSS, JS, PDFs"]
    F --> K["Cache when allowed"]
    D --> P["User dashboard, cart, API"]
    P --> N["Origin or carefully configured cache"]
```

--------------------------------------------------------------------------------------------

## 2. Amazon CloudFront Architecture and Working

### 2.1 CloudFront Architecture
Amazon CloudFront architecture consists of multiple Edge Locations, Regional Edge Caches and Origin Servers that work together to deliver content to users with low latency and high speed.

When a user requests website content, CloudFront checks whether the requested content is available in its cache. If available, it delivers the content directly to the user. Otherwise, it retrieves the content from another cache or the Origin Server.

**CloudFront architecture**

```mermaid
flowchart LR
    U["Viewer"] <-->|HTTPS| E["CloudFront Edge Location"]
    subgraph G["CloudFront global network"]
      E <-->|When applicable| R["Regional Edge Cache"]
    end
    R <-->|Origin request and response| O["Origin"]
    E <-->|Dynamic or bypass requests| O
    subgraph AWS["Example origins - choose as needed"]
      S["Amazon S3"]
      L["Application Load Balancer"]
      I["Amazon EC2"]
      H["External HTTP server"]
    end
    O -.-> S
    O -.-> L
    O -.-> I
    O -.-> H
```



### 2.3 How Amazon CloudFront Works

Step 1 – User Request
A user opens a website and requests content such as an image, video, HTML file or PDF.

Step 2 – DNS Resolution
DNS directs the user's request to a CloudFront Edge Location that can provide a fast response, usually the one with the lowest network latency.

Step 3 – Check Edge Location Cache
CloudFront checks whether the requested file is already available and valid in the Edge Location cache.

There are two possible conditions.
- Cache Hit – The requested content is available in the cache.
- Cache Miss – The requested content is unavailable in the cache.

Step 4 – Check Regional Edge Cache
If the requested content is unavailable at the Edge Location, CloudFront usually checks the Regional Edge Cache.

If the content is available there, it is sent back to the Edge Location and delivered to the user.

Step 5 – Request to Origin Server
If the content is unavailable in both caches, CloudFront sends a request to the Origin Server.

The Origin Server can be:
- Amazon S3 Bucket
- EC2 Instance
- Application Load Balancer
- External Web Server

Step 6 – Content Delivery and Caching
The Origin Server sends the requested file to CloudFront.

CloudFront starts delivering the file to the user and stores a copy in its cache according to the configured caching rules.

Step 7 – Future User Requests
When another user requests the same file through the same Edge Location, CloudFront can deliver the cached copy directly if it is still valid.

This reduces latency and the number of requests reaching the Origin Server.
- Amazon CloudFront

**Request and response flow**

```mermaid
flowchart TD
    U["User requests content"] --> D["DNS resolves CloudFront domain"]
    D --> E["CloudFront Edge Location"]
    E --> Q{"Fresh cached content?"}
    Q -->|Yes| H["Cache Hit"]
    H --> V["Return content to user"]
    Q -->|No| M["Cache Miss"]
    M --> B{"Use Regional Edge Cache?"}
    B -->|Yes| R{"Fresh content there?"}
    B -->|No| O["Request Origin Server"]
    R -->|Yes| F["Return content to Edge Location"]
    R -->|No| O
    O --> F
    F --> C["Cache response if allowed"]
    C --> V
```


----------------------------------------------------------------------------------------------

## 3. Cache Hit, Cache Miss and TTL

### 3.1 What is Caching?
Caching is the process of temporarily storing a copy of frequently requested content so that future requests can be served faster.

Amazon CloudFront stores copies of content such as images, videos, HTML files and PDFs at Edge Locations.


### 3.2 Cache Hit
- A Cache Hit occurs when the requested content is already available in the Edge Location's cache and has not expired.

- CloudFront delivers the content directly to the user.
- There is no need to send a request to the Origin Server.
- This reduces latency and improves website performance.

Example: When a user requests an image that is already cached at an Edge Location, CloudFront delivers that image directly to the user.

**Cache hit flow**

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Location
    participant O as Origin Server
    U->>E: GET image.png
    Note over E: Fresh cached copy found
    E-->>U: Return image.png
    Note over O: No origin request
```



### 3.3 Cache Miss
- A Cache Miss occurs when the requested content is not available in the cache.
- CloudFront fetches the content from a Regional Edge Cache or Origin Server.
- It delivers the content to the user and stores a copy for future requests if caching is allowed.
Example: An image is not cached, so CloudFront fetches it from the Origin Server.

**Cache miss flow**

```mermaid
sequenceDiagram
    participant U as User
    participant E as Edge Location
    participant R as Regional Edge Cache
    participant O as Origin Server
    U->>E: GET image.png
    Note over E: Cache Miss
    E->>R: Request image if applicable
    R->>O: Request image if not cached
    O-->>R: Return image
    R-->>E: Return image
    Note over E: Store copy if allowed
    E-->>U: Deliver image
```



### 3.5 Cache Hit Ratio
Cache Hit Ratio is the percentage of requests served directly from the cache compared to the total number of requests.

A higher Cache Hit Ratio generally improves application performance.

Formula

         cache hit ratio = cache hits/total requests * 100

Example
- Total Requests – 1,000
- Cache Hits – 800
- Cache Misses – 200
Cache Hit Ratio = 80%

**Cache hit ratio**

```mermaid
pie showData
    title Cache Hit Ratio - 1000 Requests
    "Cache Hits" : 800
    "Cache Misses" : 200
```



### 3.6 TTL (Time to Live)
TTL is the amount of time that CloudFront considers a cached file fresh before it needs to check for an updated version.

TTL is measured in seconds.

**TTL flow**

```mermaid
flowchart LR
    A["Content cached"] --> B["TTL active: content fresh"]
    B --> C["TTL expires"]
    C --> D["Next request"]
    D --> E["CloudFront fetches or validates content"]
    E --> A
```


-----------------------------------------------------------------------------------------

## 4. Cache Behavior and Cache Invalidation

### 4.1 Cache Behavior
Cache Behavior is a set of rules that controls how CloudFront handles incoming user requests.

It decides which origin to use, which content to cache and how long to cache it.

**Cache behavior example**

```mermaid
flowchart TD
    U["Incoming request"] --> C["CloudFront Distribution"]
    C --> P{"Path pattern"}
    P -->|/images/*| I["Image origin - caching enabled"]
    P -->|/api/*| A["API origin - caching disabled"]
    P -->|Default| D["Website origin - configured cache policy"]
```



### 4.2 Cache Invalidation 
Cache Invalidation is the process of removing old content from CloudFront cache before its TTL expires.

It allows CloudFront to fetch updated content from the Origin Server on the next request.

**Cache invalidation flow**

```mermaid
sequenceDiagram
    participant A as Administrator
    participant C as CloudFront
    participant O as Origin
    participant U as User
    A->>O: Upload new version
    A->>C: Invalidate object path
    Note over C: Invalidation completes
    U->>C: Request object
    C->>O: Fetch updated content
    O-->>C: Return new version
    C-->>U: Deliver updated content
```




------------------------------------------------------------------------------------------

## 5. Origin Access Control (OAC)

Origin Access Control (OAC) is a security feature of Amazon CloudFront that allows CloudFront to access files from a private S3 bucket.

It helps prevent users from directly accessing S3 objects through public S3 URLs.


### 5.1 How OAC Works
1. User sends a request to CloudFront.
2. CloudFront checks its cache.
3. If required, CloudFront sends a signed request to S3.
4. S3 verifies the request and bucket permissions.
5. CloudFront delivers the content to the user.

**Private S3 origin with OAC**

```mermaid
flowchart LR
    U["User"] <-->|HTTPS| C["CloudFront Distribution"]
    C -->|Signed origin request| S["Private S3 Bucket"]
    S -->|Authorized response| C
    U -.->|Direct public access denied| X["Access Denied"]
    X -.-> S
```


------------------------------------------------------------------------------------------


## 6. Amazon CloudFront Security
Amazon CloudFront provides multiple security features to protect websites, applications and content from unauthorized access and cyberattacks.

### 6.1 Signed URLs
A Signed URL is a special URL that provides temporary access to a private file.

It contains an expiration time and a digital signature that CloudFront verifies before allowing access.

### 6.2 Signed Cookies
Signed Cookies allow authorized users to access multiple private files without changing their original URLs.

**Signed URL and signed cookie access**

```mermaid
flowchart TD
    U["Authorized user"] --> S{"Access method"}
    S -->|Signed URL| A["Request a restricted file"]
    S -->|Signed Cookies| B["Request multiple restricted files"]
    A --> C["CloudFront validates signature and policy"]
    B --> C
    C --> D{"Valid access?"}
    D -->|Yes| E["Deliver requested content"]
    D -->|No| F["Access denied"]
```

