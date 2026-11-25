FROM fossa/haskell-static-alpine:ghc-9.10.3 AS builder-9.10

# By installing these separately, we prevent the dependecies of one package from conflicting with the others
RUN cabal update && \
    cabal install --install-method=copy hlint-3.10 && \
    cabal install --install-method=copy fourmolu-0.19.0.1 && \
    # cabal-fmt-0.1.12 is the latest release; its base upper bound was never
    # extended past 4.19 (it already targets Cabal-syntax 3.12). Relax base
    # only for this install so it builds under GHC 9.10 (base-4.20).
    cabal install --install-method=copy --allow-newer=base cabal-fmt-0.1.12

# Copy the built binaries into a smaller image.
FROM fossa/haskell-static-alpine:ghc-9.10.3 AS final

LABEL org.opencontainers.image.source = "https://github.com/fossas/haskell-dev-tools"

COPY --from=builder-9.10 /root/.local/bin/hlint /root/.cabal/bin/hlint
COPY --from=builder-9.10 /root/.local/bin/fourmolu /root/.cabal/bin/fourmolu
COPY --from=builder-9.10 /root/.local/bin/cabal-fmt /root/.cabal/bin/cabal-fmt
