## Classic, nesteds `andThen`s

``` elm
module Update exposing (Msg(..), update)

import Api exposing (getEvolutionChain, getPokemon, getSpecie)
import Http
import RemoteData exposing (RemoteData(..))
import Model exposing (Model, Pokemon, Specie)
import Task exposing (Task)


type Msg
    = SetSearchInput String
    | SearchPokemon
    | PokemonLoaded (Result Http.Error (Pokemon, Specie))
    | SpecieLoaded (Result Http.Error Specie)


update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        SetSearchInput value ->
            ( { model | searchInput = value }, Cmd.none )

        SearchPokemon ->
            let
                request =
                    getPokemon (String.toLower model.searchInput)
            in
            ( { model | pokemon = Loading, specie = NotAsked }
            , request
                |> Task.andThen (\pokemon ->
                    getSpecie pokemon
                        |> Task.andThen (\specie ->
                            Task.succeed (pokemon, specie)
                        )
                )
                |> Task.attempt PokemonLoaded
            )

        -- SearchPokemon ->
        --     let
        --         request =
        --             getPokemon (String.toLower model.searchInput)
        --     in
        --     ( { model | pokemon = Loading, specie = NotAsked }
        --     , Http.send PokemonLoaded (getPokemon (String.toLower model.searchInput))
        --     )

        PokemonLoaded (Ok (pokemon, specie)) ->
            ( { model | pokemon = Success pokemon, specie = Success specie }
            , Cmd.none
            )

        PokemonLoaded (Err error) ->
            ( { model | pokemon = Failure error }, Cmd.none )

        SpecieLoaded (Ok specie) ->
            ( { model | specie = Success specie }, Cmd.none )

        SpecieLoaded (Err error) ->
            ( { model | specie = Failure error }, Cmd.none )

```


## Flipped `andThen`

``` Elm
module Update exposing (Msg(..), update)

import Api exposing (getEvolutionChain, getPokemon, getSpecie)
import Http
import RemoteData exposing (RemoteData(..))
import Model exposing (Model, Pokemon, Specie)
import Task exposing (Task)


type Msg
    = SetSearchInput String
    | SearchPokemon
    | PokemonLoaded (Result Http.Error (Pokemon, Specie))

flippedAndThen : Task x a -> (a -> Task x b) -> Task x b
flippedAndThen value function =
    Task.andThen function value


update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        SetSearchInput value ->
            ( { model | searchInput = value }, Cmd.none )

        SearchPokemon ->
            let
                request =
                    getPokemon (String.toLower model.searchInput)
            in
            ( { model | pokemon = Loading, specie = NotAsked }
            , Task.attempt PokemonLoaded
                <| flippedAndThen request
                <| \pokemon -> flippedAndThen (getSpecie pokemon)
                <| \specie -> Task.succeed (pokemon, specie)
            )

        PokemonLoaded (Ok (pokemon, specie)) ->
            ( { model | pokemon = Success pokemon, specie = Success specie }
            , Cmd.none
            )

        PokemonLoaded (Err error) ->
            ( { model | pokemon = Failure error }, Cmd.none )

```

## With Commands

``` Elm
module Update exposing (Msg(..), update)

import Api exposing (getEvolutionChain, getPokemon, getSpecie)
import Http
import RemoteData exposing (RemoteData(..))
import Model exposing (Model, Pokemon, Specie)
import Task exposing (Task)


type Msg
    = SetSearchInput String
    | SearchPokemon
    | PokemonLoaded (Result Http.Error Pokemon)
    | SpecieLoaded (Result Http.Error Specie)


update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        SetSearchInput value ->
            ( { model | searchInput = value }, Cmd.none )

        SearchPokemon ->
            let
                request =
                    getPokemon (String.toLower model.searchInput)
            in
            ( { model | pokemon = Loading, specie = NotAsked }
            , Http.send PokemonLoaded (getPokemon (String.toLower model.searchInput))
            )

        PokemonLoaded (Ok pokemon) ->
            ( { model | pokemon = Success pokemon, specie = Loading }
            , Http.send SpecieLoaded (getSpecie pokemon)
            )

        PokemonLoaded (Err error) ->
            ( { model | pokemon = Failure error }, Cmd.none )

        SpecieLoaded (Ok specie) ->
            ( { model | specie = Success specie }, Cmd.none )

        SpecieLoaded (Err error) ->
( { model | specie = Failure error }, Cmd.none )
```