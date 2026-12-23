# syntax=docker/dockerfile:1

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src

# Le .csproj seul d'abord : la restauration NuGet reste en cache tant que les dépendances ne changent pas
COPY Worker.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release --no-restore --self-contained false -o /app/publish

# ---- Étape 2 : image finale (runtime seulement, sans SDK) ----
FROM mcr.microsoft.com/dotnet/runtime:7.0 AS final
ENV DOTNET_EnableDiagnostics=0

RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app

WORKDIR /app
COPY --from=build --chown=app:app /app/publish .

USER app

# Le worker n'a pas de port HTTP : il écrit un fichier "heartbeat" toutes les 5 s (voir Program.cs).
# Le conteneur est sain si ce fichier a été modifié il y a moins de 30 s.
HEALTHCHECK --interval=15s --timeout=3s --start-period=20s --retries=3 \
  CMD ["sh", "-c", "test $(( $(date +%s) - $(stat -c %Y /tmp/worker-alive) )) -lt 30"]

ENTRYPOINT ["dotnet", "Worker.dll"]
