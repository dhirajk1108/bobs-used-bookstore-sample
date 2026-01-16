# Next Steps

## Transformation Status

The transformation appears to be **successful** - no build errors were detected in any of the projects within the solution. All five projects (Bookstore.Data, Bookstore.Domain.Tests, Bookstore.Cdk, Bookstore.Web, and Bookstore.Domain) have been successfully migrated to cross-platform .NET.

## Validation Steps

### 1. Verify Target Framework

Confirm that all projects are targeting the appropriate .NET version:

```bash
dotnet list package --framework
```

Review each `.csproj` file to ensure the `<TargetFramework>` is set to a modern .NET version (net6.0, net7.0, or net8.0).

### 2. Restore and Build Verification

Execute a clean build to ensure all dependencies resolve correctly:

```bash
dotnet clean
dotnet restore
dotnet build --configuration Release
```

### 3. Run Unit Tests

Execute the test suite to verify functionality remains intact:

```bash
dotnet test --configuration Release --verbosity normal
```

Review test results for any failures or warnings that may indicate runtime behavioral differences.

### 4. Check Package Compatibility

List all NuGet packages and verify they are compatible with the target framework:

```bash
dotnet list package --outdated
dotnet list package --deprecated
```

Update any outdated or deprecated packages that have known compatibility issues.

### 5. Runtime Testing

Run the web application locally to verify runtime behavior:

```bash
cd app/Bookstore.Web
dotnet run
```

Test key application workflows:
- Database connectivity and data access operations
- User authentication and authorization (if applicable)
- API endpoints or web page rendering
- External service integrations

### 6. Configuration Review

Examine configuration files for framework-specific settings:

- Review `appsettings.json` and environment-specific configuration files
- Verify connection strings are correctly formatted
- Check logging configuration for compatibility with modern .NET logging providers
- Validate any dependency injection registrations in `Program.cs` or `Startup.cs`

### 7. Cross-Platform Validation

If cross-platform compatibility is a requirement, test the application on multiple operating systems:

```bash
# On Linux or macOS
dotnet build
dotnet test
dotnet run --project app/Bookstore.Web
```

Verify file path handling, case sensitivity, and platform-specific dependencies function correctly.

### 8. CDK Infrastructure Validation

Review and test the AWS CDK project:

```bash
cd app/Bookstore.Cdk
dotnet build
cdk synth
```

Verify that the CDK stack synthesizes correctly and infrastructure definitions are valid.

### 9. Performance Baseline

Establish performance baselines for comparison with the legacy application:

- Measure application startup time
- Profile memory usage during typical operations
- Record response times for critical endpoints or operations

### 10. Dependency Analysis

Review the dependency graph to identify potential issues:

```bash
dotnet list package --include-transitive
```

Ensure no legacy .NET Framework-specific packages remain in the dependency tree.

## Deployment Preparation

### 1. Publish the Application

Create a production-ready build:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj \
  --configuration Release \
  --output ./publish \
  --self-contained false
```

### 2. Verify Published Output

Inspect the `./publish` directory to ensure:
- All necessary assemblies are present
- Configuration files are included
- Static assets (wwwroot contents) are copied correctly

### 3. Test Published Application

Run the published application to verify it functions independently:

```bash
cd publish
dotnet Bookstore.Web.dll
```

### 4. Environment-Specific Configuration

Prepare configuration for target deployment environments:
- Set up environment variables for sensitive data
- Configure connection strings for production databases
- Adjust logging levels appropriately

### 5. Deploy Using CDK

If using the CDK project for infrastructure deployment:

```bash
cd app/Bookstore.Cdk
cdk deploy
```

Monitor the deployment process and verify all resources are created successfully.

## Post-Deployment Validation

1. **Smoke Testing**: Execute basic functionality tests in the deployed environment
2. **Monitor Logs**: Review application logs for errors or warnings
3. **Health Checks**: Verify any configured health check endpoints respond correctly
4. **Database Migrations**: Confirm database schema updates (if any) applied successfully
5. **Performance Monitoring**: Compare production performance against established baselines

## Documentation Updates

Update project documentation to reflect:
- New target framework version
- Updated build and deployment procedures
- Any API or behavioral changes resulting from the migration
- New system requirements for development and runtime environments