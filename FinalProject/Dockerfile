# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src

# Copy project file and restore dependencies
COPY ["FinalProject.csproj", "."]
RUN dotnet restore "./FinalProject.csproj"

# Copy the rest of the project files and publish
COPY . .
RUN dotnet publish "FinalProject.csproj" -c Release -o /app/publish

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

# Expose port 80
EXPOSE 80

# Entry point
ENTRYPOINT ["dotnet", "FinalProject.dll"]
