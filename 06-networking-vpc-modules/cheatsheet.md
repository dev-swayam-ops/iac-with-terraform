# Cheatsheet: Networking (VPC Modules)

## VPC Configuration

| Component | Resource Type | Purpose | Key Attributes |
|-----------|---------------|---------|----------------|
| VPC | `aws_vpc` | Virtual network | cidr_block, enable_dns_hostnames |
| Public Subnet | `aws_subnet` | Internet-accessible | vpc_id, cidr_block, map_public_ip_on_launch |
| Private Subnet | `aws_subnet` | Internal only | vpc_id, cidr_block |
| Internet Gateway | `aws_internet_gateway` | VPC ↔ Internet | vpc_id |
| NAT Gateway | `aws_nat_gateway` | Private → Internet | subnet_id, allocation_id |
| Elastic IP | `aws_eip` | Static public IP | domain = vpc |

## Routing

| Resource | Purpose | Example |
|----------|---------|---------|
| `aws_route_table` | Define routes | Route to IGW or NAT |
| `aws_route_table_association` | Apply routes to subnet | Attach RT to subnet |
| `aws_route` | Add route rule | 0.0.0.0/0 → igw-xxx |

## Common Routing Patterns

### Public Subnet Route
```hcl
resource "aws_route" "public" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.main.id
}
```

### Private Subnet Route (via NAT)
```hcl
resource "aws_route" "private" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.main.id
}
```

## CIDR Calculations

| Function | Purpose | Example |
|----------|---------|---------|
| `cidrsubnet(prefix, newbits, netnum)` | Calculate subnet CIDR | `cidrsubnet("10.0.0.0/16", 2, 0)` = 10.0.0.0/18 |

### Subnet Layout Example
```
VPC: 10.0.0.0/16
  Public-1: 10.0.0.0/18   (count.index 0)
  Public-2: 10.0.64.0/18  (count.index 1)
  Private-1: 10.0.128.0/18 (count.index 2)
  Private-2: 10.0.192.0/18 (count.index 3)
```

## Network ACLs

| Syntax | Purpose |
|--------|---------|
| `aws_network_acl` | Subnet-level firewall |
| `rule_no` | Rule order (100, 110, 120...) |
| `protocol` | "tcp", "udp", or "-1" (all) |
| `action` | "allow" or "deny" |
| `from_port / to_port` | Port range |

## Network ACL Example

```hcl
resource "aws_network_acl" "public" {
  vpc_id     = aws_vpc.main.id
  subnet_ids = aws_subnet.public[*].id
  
  ingress {
    protocol   = "tcp"
    rule_no    = 100
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 80
    to_port    = 80
  }
  
  egress {
    protocol   = "-1"
    rule_no    = 100
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 0
    to_port    = 0
  }
}
```

## VPC Endpoints

| Type | Purpose | Example |
|------|---------|---------|
| Gateway | S3, DynamoDB | `aws_vpc_endpoint` |
| Interface | Other AWS services | `aws_vpc_endpoint` with type = "Interface" |

## VPC Flow Logs

```hcl
resource "aws_cloudwatch_log_group" "vpc_flow_log" {
  name = "/aws/vpc/flowlogs"
}

resource "aws_iam_role" "flow_log" {
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "vpc-flow-logs.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_flow_log" "vpc" {
  iam_role_arn    = aws_iam_role.flow_log.arn
  log_destination = aws_cloudwatch_log_group.vpc_flow_log.arn
  traffic_type    = "ALL"
  vpc_id          = aws_vpc.main.id
}
```

## Module Pattern: 2 Public + 2 Private Subnets

```hcl
# Public subnets (with IGW route)
resource "aws_subnet" "public" {
  count                   = 2
  cidr_block              = cidrsubnet(var.vpc_cidr, 2, count.index)
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
}

# Private subnets (with NAT route)
resource "aws_subnet" "private" {
  count      = 2
  cidr_block = cidrsubnet(var.vpc_cidr, 2, count.index + 2)
  availability_zone = data.aws_availability_zones.available.names[count.index]
}
```

## Data Sources for Networking

| Source | Purpose | Example |
|--------|---------|---------|
| `data.aws_availability_zones` | Get AZs in region | Subnets in different AZs |
| `data.aws_vpc` | Query VPC by ID/CIDR | Reference existing VPC |
| `data.aws_subnet` | Query subnets | Get specific subnet |

## VPC Peering

```hcl
# Requester
resource "aws_vpc_peering_connection" "main" {
  vpc_id      = aws_vpc.main.id
  peer_vpc_id = aws_vpc.peer.id
}

# Accepter
resource "aws_vpc_peering_connection_accepter" "peer" {
  vpc_peering_connection_id = aws_vpc_peering_connection.main.id
  auto_accept              = true
}

# Add route to peer VPC
resource "aws_route" "peer" {
  route_table_id            = aws_route_table.main.id
  destination_cidr_block    = aws_vpc.peer.cidr_block
  vpc_peering_connection_id = aws_vpc_peering_connection.main.id
}
```

## Conditional NAT Gateway

```hcl
# Disable NAT for dev, enable for prod
resource "aws_nat_gateway" "main" {
  count = var.environment == "prod" ? 2 : 0
  # ... rest of config
}
```

## Best Practices

| Practice | Example |
|----------|---------|
| Use data source for AZs | `data.aws_availability_zones.available` |
| Spread subnets across AZs | Different index in each AZ |
| High-availability NAT | One NAT per AZ |
| Version module for changes | modules/vpc/v1, modules/vpc/v2 |
| Tag all resources | Name, Environment, Project |
| Documented variables | description and type for all vars |
