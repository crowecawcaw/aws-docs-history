

# Considerations for subnets associated with route server route tables

If a VPC route table has dynamic routes from a route server, it must stay explicitly associated with at least one subnet. Because of this:
+ You can delete subnets associated with the route table as long as at least one other subnet stays associated with it.
+ If you try to delete the last subnet associated with the route table while dynamic routes are present, the request fails with a `DependencyViolation` error. The error message says the route table has a dependent dynamic route.

To delete the last associated subnet, first do one of the following:
+ Withdraw the advertised prefixes from your route server peers, or turn off route propagation to the route table.
+ Associate the route table with another subnet.

For more information, see [Delete a subnet](subnet-deleting.md).