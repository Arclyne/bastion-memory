---
tipo: mapa-codigo
generado: sí (herramientas/mapa_codigo.py; no editar a mano; ver herramientas/LEEME.md)
---
# Mapa del código

Formato. proyectos: `Proyecto | framework | ref:proyectos | paq:paquetes`. tipos: `Nombre TipoLíneas | miembros públicos` (C clase, R record, I interfaz, E enum, S struct; `~` interno; `+N` = N más sin listar). contratos: `Operación(parámetros) -> retorno [oneway] !fallas`. tablas: `Tabla | script | columnas`. Qué hace cada proyecto: [[sistemas]]. Valores: [[valores]]. Qué caso de uso usa cada cosa: `python3 herramientas/ver.py casos`.

# huella
repo=bastion commit=00d4edce rama=main generado=2027-01-02
huella: archivos=1661 lineas=189632 codigo=9774cb54 sql=cb4607ea
# solucion
Bastion.slnx
# proyectos
Bastion.Client.Networking | heredado | ref:Bastion.Contracts | paq:System.ServiceModel.NetTcp,System.ServiceModel.Primitives,log4net
Bastion.Client | heredado | ref:Bastion.Client.Networking,Bastion.Domain,Bastion.Logging | paq:Gum.MonoGame,Gum.Shapes.MonoGame,KernSmith.MonoGameGum,MonoGame.Content.Builder.Task,MonoGame.Framework.DesktopGL,QRCoder,log4net
Bastion.Contracts | netstandard2.0 | ref:- | paq:System.ServiceModel.Primitives
Bastion.Domain | heredado | ref:- | paq:-
Bastion.Logging | heredado | ref:- | paq:log4net
Bastion.Server.Adapters | heredado | ref:Bastion.Domain,Bastion.Server.Application | paq:MailKit,Microsoft.EntityFrameworkCore.SqlServer,log4net
Bastion.Server.Application | heredado | ref:Bastion.Domain | paq:log4net
Bastion.Server.Host | heredado | ref:Bastion.Contracts,Bastion.Logging,Bastion.Server.Adapters,Bastion.Server.Application | paq:CoreWCF.NetTcp,CoreWCF.Primitives,Microsoft.Extensions.Logging.Log4Net.AspNetCore,log4net
Bastion.Client.Tests | heredado | ref:Bastion.Client,Bastion.Client.Networking,Bastion.Contracts | paq:-
Bastion.Contracts.Tests | heredado | ref:Bastion.Contracts | paq:-
Bastion.Domain.Tests | heredado | ref:Bastion.Domain | paq:-
Bastion.Logging.Tests | heredado | ref:Bastion.Logging | paq:-
Bastion.Server.Adapters.Persistence.Tests | heredado | ref:Bastion.Server.Adapters | paq:Testcontainers.MsSql
Bastion.Server.Adapters.Tests | heredado | ref:Bastion.Server.Adapters | paq:-
Bastion.Server.Application.Tests | heredado | ref:Bastion.Server.Application | paq:-
Bastion.Server.Host.Tests | heredado | ref:Bastion.Contracts,Bastion.Server.Host | paq:System.ServiceModel.NetTcp
Bastion.Server.Integration.Tests | heredado | ref:Bastion.Server.Host | paq:Testcontainers.MsSql
# pruebas
Bastion.Client.Tests | clases=124 pruebas=3052
Bastion.Contracts.Tests | clases=1 pruebas=5
Bastion.Domain.Tests | clases=56 pruebas=664
Bastion.Logging.Tests | clases=1 pruebas=6
Bastion.Server.Adapters.Persistence.Tests | clases=8 pruebas=25
Bastion.Server.Adapters.Tests | clases=7 pruebas=31
Bastion.Server.Application.Tests | clases=59 pruebas=1371
Bastion.Server.Host.Tests | clases=37 pruebas=931
Bastion.Server.Integration.Tests | clases=1 pruebas=3
# contratos
## IAccountService
LogIn(credentials,device) -> PlayerSession !InvalidCredentialsFault,AccountRestrictedFault,TwoFactorRequiredFault,OutdatedClientFault
CompleteLogIn(answer,device) -> PlayerSession !InvalidVerificationFault,LoginCodeRejectedFault,AccountRestrictedFault
SendLoginEmailCode(verificationToken,device) -> void !InvalidVerificationFault,AccountRestrictedFault,EmailCodeNotSentFault
CompleteLogInWithEmailCode(answer,device) -> PlayerSession !InvalidVerificationFault,LoginCodeRejectedFault,AccountRestrictedFault
AbandonLogIn(verificationToken,device) -> void oneway
EnterAsGuest(device) -> PlayerSession !InvalidCredentialsFault,GuestEntryRejectedFault,OutdatedClientFault
## IAccountSettingsService
ChangePassword(sessionToken,form) -> int !InvalidSessionFault,PasswordChangeRejectedFault,AccountRestrictedFault
ChangePreferredLanguage(sessionToken,languageCode) -> void !InvalidSessionFault,UnsupportedLanguageFault
LogOut(sessionToken) -> void !InvalidSessionFault
## ITwoFactorService
IsTwoFactorEnabled(sessionToken) -> bool !InvalidSessionFault,TwoFactorRejectedFault
StartEnablingTwoFactor(sessionToken,password) -> TwoFactorSetup !InvalidSessionFault,TwoFactorRejectedFault,AccountRestrictedFault
CompleteEnablingTwoFactor(sessionToken,answer) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault
AbandonEnablingTwoFactor(sessionToken,verificationToken) -> void oneway
StartDisablingTwoFactor(sessionToken,password) -> IssuedVerification !InvalidSessionFault,TwoFactorRejectedFault,AccountRestrictedFault
CompleteDisablingTwoFactor(sessionToken,answer) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault
SendRemovalEmailCode(sessionToken,verificationToken) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault,EmailCodeNotSentFault
CompleteDisablingWithEmailCode(sessionToken,answer) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault
AbandonDisablingTwoFactor(sessionToken,verificationToken) -> void oneway
## IChatService
SendChatMessage(sessionToken,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
OpenLobbyChat(sessionToken) -> LobbyChatLog !InvalidSessionFault,ChatChannelForbiddenFault
SendMatchChatMessage(sessionToken,matchId,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
## IFriendshipService
ListFriends(sessionToken) -> FriendList !InvalidSessionFault,FriendshipRejectedFault
SearchPlayers(sessionToken,text) -> PlayerSearchEntry[] !InvalidSessionFault,FriendshipRejectedFault
SendFriendRequest(sessionToken,friendCode) -> FriendRequestResult !InvalidSessionFault,FriendshipRejectedFault
ListFriendRequests(sessionToken) -> FriendRequestList !InvalidSessionFault,FriendshipRejectedFault
AcceptFriendRequest(sessionToken,requesterFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
RejectFriendRequest(sessionToken,requesterFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
CancelFriendRequest(sessionToken,recipientFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
RemoveFriend(sessionToken,friendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
## ILeaderboardService
ListLeaderboardPage(sessionToken,selection) -> LeaderboardPage !InvalidSessionFault,LeaderboardRejectedFault
SearchLeaderboardPlayers(sessionToken,searchTerm) -> LeaderboardEntry[] !InvalidSessionFault,LeaderboardRejectedFault
## IMatchHistoryService
ListMatchHistory(sessionToken,selection) -> MatchHistoryPage !InvalidSessionFault,MatchHistoryRejectedFault
## IMatchService
AbandonMatch(sessionToken,matchId) -> void !InvalidSessionFault,MatchNotJoinedFault
PreviewAbandonment(sessionToken,matchId) -> AbandonmentPreview !InvalidSessionFault,MatchNotJoinedFault
MovePawn(sessionToken,pawnMove) -> void !InvalidSessionFault,MatchNotJoinedFault,NotYourTurnFault,IllegalMoveFault
PlaceWall(sessionToken,wall) -> void !InvalidSessionFault,MatchNotJoinedFault,NotYourTurnFault,IllegalWallFault
FindOngoingMatch(sessionToken) -> OngoingMatch !InvalidSessionFault
RejoinMatch(sessionToken,matchId) -> MatchSnapshot !InvalidSessionFault,MatchNotJoinedFault
ResumeMatch(sessionToken,matchId) -> MatchSnapshot !InvalidSessionFault,MatchNotJoinedFault
OfferDraw(sessionToken,matchId) -> void !InvalidSessionFault,MatchNotJoinedFault,DrawOfferRejectedFault
RespondToDraw(sessionToken,matchId,isAccepted) -> void !InvalidSessionFault,MatchNotJoinedFault,DrawNotPendingFault
## IMatchmakingService
StartSearch(sessionToken,options) -> void !InvalidSessionFault,SearchRejectedFault
CancelSearch(sessionToken) -> void !InvalidSessionFault
ConfirmPresence(sessionToken) -> void !InvalidSessionFault
## INotificationCallback
Notify(notification) -> void oneway
## IConversationService
ListConversations(sessionToken) -> ConversationEntry[] !InvalidSessionFault,ChatChannelForbiddenFault
OpenConversation(sessionToken,friendCode) -> PrivateConversationLog !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
SendPrivateMessage(sessionToken,friendCode,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
MarkConversationRead(sessionToken,friendCode) -> void !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
## IProfileService
GetEditableProfile(sessionToken) -> ProfileContent !InvalidSessionFault,ProfileRejectedFault
SaveProfile(sessionToken,profile) -> ProfileContent !InvalidSessionFault,ProfileRejectedFault
GetProfile(sessionToken,nickname) -> PlayerProfileCard !InvalidSessionFault,ProfileRejectedFault
ChangePhoto(sessionToken,photo) -> string !InvalidSessionFault,ProfileRejectedFault
RemovePhoto(sessionToken) -> void !InvalidSessionFault,ProfileRejectedFault
GetPhoto(sessionToken,nickname) -> byte[] !InvalidSessionFault,ProfileRejectedFault
## IRegistrationService
Register(form,device) -> VerificationCodeDelivery !RegistrationRejectedFault,OutdatedClientFault
CheckNickname(nickname) -> NicknameCheckResult
VerifyEmail(identifier,code,device) -> void !EmailVerificationRejectedFault
ResendVerificationCode(identifier,device) -> VerificationCodeDelivery !EmailVerificationRejectedFault,EmailVerificationResendThrottledFault
## IReportService
ReportPlayer(sessionToken,form) -> void !InvalidSessionFault,ReportRejectedFault
## IRoomInvitationService
InviteFriend(sessionToken,challenge) -> RoomState !InvalidSessionFault,RoomInvitationRejectedFault,RoomRejectedFault
AcceptInvitation(sessionToken,hostNickname) -> RoomState !InvalidSessionFault,RoomInvitationRejectedFault,RoomRejectedFault
DeclineInvitation(sessionToken,hostNickname) -> void !InvalidSessionFault,RoomInvitationRejectedFault
## IRoomService
CreateRoom(sessionToken,options) -> RoomState !InvalidSessionFault,RoomRejectedFault
JoinRoom(sessionToken,code) -> RoomState !InvalidSessionFault,RoomRejectedFault
SetReady(sessionToken,isReady) -> RoomState !InvalidSessionFault,RoomRejectedFault
ChangeOptions(sessionToken,options) -> RoomState !InvalidSessionFault,RoomRejectedFault
StartMatch(sessionToken) -> void !InvalidSessionFault,RoomRejectedFault
KickPlayer(sessionToken,nickname) -> RoomState !InvalidSessionFault,RoomRejectedFault
LeaveRoom(sessionToken) -> void !InvalidSessionFault
FindOwnRoom(sessionToken) -> OwnRoomResult !InvalidSessionFault
## ISessionService
Subscribe(sessionToken) -> void !InvalidSessionFault
KeepAlive() -> void
# tipos
## Bastion.Client
BastionGame C333
Program C62 | Main
## Bastion.Client.Controls
AvatarView C86
CheckField C27
CountBadge C37
HoverHint C32
IconPillButton C56
InputChain C72 | FocusFirst,ReleaseFocus
KeyboardHold C33 | ForgetField,GiveBack,Take
LanguagePicker C19
LoadingSpinner C53 | Activity
ModalLayer C44
NoticeBox C138
PasswordField C34
RevealToggle C51
SingleLineInput C29 | Attach
SocialNetworkIconView C40
StepDots C92
TabButton C40
TextField C20
## Bastion.Client.Localization
ILanguagePreferenceStore I8 | LoadCultureName,SaveCultureName
ILanguageService I52 | ChangeLanguage,LoadInitialLanguage,RestoreDeviceLanguage,ShowAccountLanguage
LanguageCatalog C73 | FindByCultureName,FindClosest,FindPreferred
LanguagePreferenceStore C59 | LoadCultureName,SaveCultureName
LanguageService C208 | ChangeLanguage,LoadInitialLanguage,RestoreDeviceLanguage,ShowAccountLanguage
PlacementText C23 | Show
PlayerNameText C22 | Show
SupportedLanguage R28 | ToString
## Bastion.Client.Networking
ServerConnection C156 | Dispose
## Bastion.Client.Networking.Accounts
AccountContractTranslator C222 | ToAnswer,ToEmailAnswer,ToOutdatedClientException,ToPendingVerification,ToServiceCallException,ToSetup
AccountRestrictedException C21
AccountRestriction E10 | Locked,Pending,Suspended,Banned,TooManyAttempts
EmailCodeNotSentException C19
EmailCodeNotSentReason E7 | TooSoon,DeliveryFailed
InvalidVerificationException C29
LoggedInSession C25
PendingVerification R18
## Bastion.Client.Networking.Accounts.Login
AccountClient C149 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,EnterAsGuest,LogIn,SendLoginEmailCode
GuestEntryRejectedException C18
IAccountClient I16 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,EnterAsGuest,LogIn,SendLoginEmailCode
InvalidCredentialsException C29
LoginCodeRejectedException C19
LoginCodeRejection E8 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
LoginCredentials C19
OutdatedClientException C17
TwoFactorRequiredException C17
## Bastion.Client.Networking.Accounts.Settings
AccountSettingsClient C82 | ChangePassword,ChangePreferredLanguage,LogOut
IAccountSettingsClient I10 | ChangePassword,ChangePreferredLanguage,LogOut
PasswordChangeRejectedException C16
PasswordChangeRejection E9 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
## Bastion.Client.Networking.Accounts.TwoFactor
AuthenticatorSetup R23
ITwoFactorClient I22 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorClient C159 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorRejectedException C19
TwoFactorRejection E12 | WrongCode,AttemptsExhausted,CodeAlreadyUsed,WrongPassword,AlreadyEnabled,AlreadyDisabled,GuestAccount
## Bastion.Client.Networking.Channels
ChannelLifecycle C122 | ApplyCertificateValidation,CallAndClose,CloseOrAbort,CreateAddress,CreateBinding,CreateLargeMessageBinding
ConnectionLostException C29
DeviceIdentity C27 | GetClientVersion,GetFingerprint
IReconnectionRequester I8 | RequestReconnection
IServiceChannel I11 | Call
ISessionChannelFactory I8 | CreateChannel
ServerAddress C57 | Create,GetCertificateThumbprint
ServerErrorException C29
ServerUnreachableException C29
ServiceChannel C52 | Call,Dispose
ServiceFailureTranslator C23 | ToServiceCallException
SessionChannelFactory C33 | CreateChannel,Dispose
ThumbprintX509CertificateValidator C40 | Validate
WatchedServiceChannel C56 | Call
## Bastion.Client.Networking.Chat
ChatAuthor R18
ChatChannelForbiddenException C29
ChatClient C96 | OpenLobbyChat,SendLobbyChatMessage,SendMatchChatMessage
ChatContractTranslator C74 | ToChatMessage,ToMessageRejectedException,ToRejection,ToTranscript
ChatMessage R22
ChatMessageRejectedException C19
ChatMuteStatus R5
ChatRejection E11 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatClient I18 | OpenLobbyChat,SendLobbyChatMessage,SendMatchChatMessage
LobbyChatTranscript R23
## Bastion.Client.Networking.Friends
FoundPlayer R18
FriendClient C143 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
FriendContractTranslator C155 | ToFoundPlayers,ToFriendListing,ToFriendRequestListing,ToListedFriend,ToOutcome,ToPendingRequest,ToPlayerTag,ToRejection,ToRelationship
FriendListing R23
FriendPresence E7 | Connected,Disconnected
FriendRelationship E10 | None,RequestSent,RequestReceived,AlreadyFriends,OwnAccount
FriendRequestListing R26
FriendRequestOutcome E7 | RequestSent,FriendshipStarted
FriendshipRejectedException C16
FriendshipRejection E14 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends,GuestAccount
IFriendClient I22 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
ListedFriend R21
PendingFriendRequest R21
PlayerTag R19
## Bastion.Client.Networking.MatchHistory
HistoryEndFilter E10 | Any,Goal,Timeout,Draw,Abandonment
HistoryLineup R21
HistoryMatch R23
HistoryModeFilter E9 | Any,Classic,FourPlayers,Quick
HistoryOutcome R14
HistoryPage R22
HistoryResult E8 | Won,Lost,Draw
IMatchHistoryClient I6 | ListMatchHistory
MatchHistoryClient C58 | ListMatchHistory
MatchHistoryContractTranslator C125 | ToHistoryPage,ToMatchHistorySelection,ToRejection
MatchHistoryQuery R3
MatchHistoryRejectedException C16
MatchHistoryRejection E7 | InvalidSelection,GuestAccount
MatchPeriod R8
## Bastion.Client.Networking.Matches
IMatchClient I47 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw,ResumeMatch
MatchClient C217 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw,ResumeMatch
MatchContractTranslator C211 | ToDrawOfferRejectedException,ToEndedMatchReason,ToIllegalWallException,ToMatchEndedEventArgs,ToParticipationEndedEventArgs,ToPawnMove,ToPlacedOrientation,ToPreviewedAbandonment,ToWallPlacement
MatchNotJoinedException C29
PreviewedAbandonment R14
## Bastion.Client.Networking.Matches.Closure
EndedMatchReason E11 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
PlayerStanding R18
StandingResult E9 | StillPlaying,Won,Lost,Draw
## Bastion.Client.Networking.Matches.Connection
FoundOngoingMatch R14
MatchSnapshotTranslator C110 | ToOngoingMatch,ToRejoinedMatch
RejoinedMatch R31
RejoinedMove R16
RejoinedPlayer R23
## Bastion.Client.Networking.Matches.Draws
DrawNotPendingException C29
DrawOfferRefusal E8 | NotTwoPlayers,AlreadyOffered,TooSoon
DrawOfferRejectedException C19
## Bastion.Client.Networking.Matches.Moves
ChosenPawnMove R21
ChosenWall R12
IllegalMoveException C29
IllegalWallException C19
NotYourTurnException C22
PlacedWallOrientation E7 | Horizontal,Vertical
WallPlacementRejection E9 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Client.Networking.Matchmaking
FoundMatchFormat R3
FoundMatchParticipant R24
IMatchmakingClient I23 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingClient C139 | CancelSearch,ConfirmPresence,StartSearch
RankedGameMode E8 | Classic,FourPlayers,Quick
RankedSearchChoice R14
SearchEndReason E7 | PresenceExpired,MatchCreationFailed
SearchRejectedException C16
SearchRejection E10 | NotificationsUnavailable,UnfinishedMatch,InRoom,GuestAccount,InvalidChoice
## Bastion.Client.Networking.Notifications
INotificationClient I69 | Abort,Connect,Disconnect
NotificationCallback C546 | Notify
NotificationClient C455 | Abort,Connect,Disconnect,Dispose,RequestReconnection
SanctionAppliedEventArgs C17
## Bastion.Client.Networking.Notifications.Chat
ChatMessagePostedEventArgs C16
MatchChatMessagePostedEventArgs C19
PrivateMessagePostedEventArgs C21
## Bastion.Client.Networking.Notifications.Friends
FriendPresenceChangedEventArgs C19
FriendshipRequestedEventArgs C16
FriendshipStartedEventArgs C16
## Bastion.Client.Networking.Notifications.Matches
DrawEventArgs C10
MatchEndedEventArgs C22
OpponentConnectionEventArgs C10
ParticipationEndedEventArgs C28
PawnMovedEventArgs C18
WallPlacedEventArgs C23
## Bastion.Client.Networking.Notifications.Matchmaking
MatchFoundEventArgs C24
PresenceRequestedEventArgs C13
SearchEndedEventArgs C14
## Bastion.Client.Networking.Notifications.Rooms
RoomClosedEventArgs C19
RoomInvitationEndedEventArgs C23
RoomInvitationStartedEventArgs C23
RoomUpdatedEventArgs C16
## Bastion.Client.Networking.PrivateChat
ConversationClient C107 | ListConversations,MarkConversationRead,OpenConversation,SendMessage
ConversationContact R19
ConversationContractTranslator C66 | ToPreviews,ToPrivateMessage,ToSender,ToTranscript
ConversationPreview R22
ConversationTranscript R28
IConversationClient I15 | ListConversations,MarkConversationRead,OpenConversation,SendMessage
PrivateMessage R21
## Bastion.Client.Networking.Profiles
EditableProfile R21
HeadToHead R17
IProfileClient I16 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
MatchTally R3
ModeRecord R22
PlayerAvatar R24
PlayerProfile R25
ProfileClient C104 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
ProfileContractTranslator C129 | ToEditableProfile,ToPlayerProfile,ToProfileContent,ToServiceCallException
ProfileOwner R27
ProfileRejectedException C24
ProfileRejection E12 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
ProfileShowcase R20
SharedMatch R24
SharedMatchResult E8 | ViewerWon,ShownPlayerWon,Draw
SharedRecord R22
## Bastion.Client.Networking.Ranking
EloSummary R3
ILeaderboardClient I10 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardClient C72 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardContractTranslator C152 | ToLeaderboardSearchTerm,ToLeaderboardSelection,ToRankingEntries,ToRankingGameMode,ToRankingPage,ToRejection
RankingEntry R31
RankingGameMode E8 | Classic,FourPlayers,Quick
RankingPage R24
RankingPaging R3
RankingRejectedException C16
RankingRejection E8 | GuestAccount,MissingQuery,GameModeUnavailable
RankingScope E7 | Global,Friends
RankingSearchTerm R18
RankingSelection R3
## Bastion.Client.Networking.Registrations
AccountRegistration C20
AnswerField E11 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
EmailVerificationRejectedException C16
EmailVerificationRejection E7 | Invalid,Expired
EmailVerificationResendThrottledException C16
IRegistrationClient I12 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
NicknameAvailability E9 | Available,Invalid,NotAllowed,InUse
NicknameCheck R10
RegistrationClient C136 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
RegistrationContractTranslator C167 | ToCheck,ToDelivery,ToEmailVerificationRejection,ToForm,ToRejection
RegistrationProblem E10 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
RegistrationRejectedException C17
RegistrationRejection R14
VerificationCodeDelivery E7 | Sent,NotSent
## Bastion.Client.Networking.Reports
IReportClient I6 | ReportPlayer
ReportClient C50 | ReportPlayer
ReportContractTranslator C63 | ToPlayerReportForm,ToRejection
ReportRejectedException C19
ReportRejection E11 | GuestAccount,InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
ReportRequest R14
ReportedConduct E10 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
SanctionReach E7 | Chat,Account
## Bastion.Client.Networking.Rooms
IRoomClient I31 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
IRoomInvitationClient I17 | AcceptInvitation,DeclineInvitation,InviteFriend
InvitationEndReason E9 | Declined,Expired,Withdrawn,Accepted
InvitationRejectedException C19
InvitationRejection E13 | GuestAccount,NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
OwnRoom C56 | CreateInRoom,CreateOutsideRoom,GetRoom
PrivateRoom R18
PrivateRoomGameMode E8 | Classic,FourPlayers,Quick
PrivateRoomInvitee R10
PrivateRoomMember R18
PrivateRoomOptions R3
RoomClient C164 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RoomCloseReason E8 | HostLeft,Kicked,Idle
RoomContractTranslator C166 | ToCloseReason,ToOwnRoom,ToPrivateRoom,ToPrivateRoomOptions,ToRejection,ToRoomOptions
RoomInvitationClient C125 | AcceptInvitation,DeclineInvitation,InviteFriend
RoomInvitationContractTranslator C89 | ToEndedEventArgs,ToFriendChallenge,ToRejection,ToStartedEventArgs
RoomRejectedException C19
RoomRejection E21 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidOptions,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable,GuestAccount
## Bastion.Client.Networking.Sessions
InvalidSessionException C29
## Bastion.Client.Platform
Clipboard C29 | CopyText
ImageFileCheck C53 | FindDefect
ImageSizeReader C50 | ReadSize
JpegOrientationReader C96 | ReadOrientation
JpegScanCounter C41 | CountScans
JpegSegments C75 | FindFirst,FindMarker,HasSegmentLength,IsJpeg
PhotoSquareSampler C158 | SampleRoundSquare
PngPixelData C67 | IsWithinSize
ProfilePhotoPreparer C143 | Prepare
ScreenHost C101 | ShowScreen
SourcePixels R12
SystemWebBrowser C20 | Open
WindowPhotoDropSource C39 | Dispose
struct R16
## Bastion.Client.Screens
AccountLockText C29 | DescribeLock,DescribeWait
AnswerPause C30 | IsOver,Start
BadgeText C16 | FormatCount
ChoiceDialogView C38 | AddChoice
ConnectionBadge C88 | AddFooter
DialogCard C50
IAcceptingScreen I8 | AcceptTopmost
IClipboard I8 | CopyText
IDismissibleScreen I6 | DismissTopmost
IFocusableScreen I6 | FocusFirstField
INavigator I23 | ExitGame,ReturnToLogin,ShowEmailVerification,ShowLogin,ShowLoginAfterVerification,ShowLoginCode,ShowMainMenu,ShowRegistration
IPhotoDropSource I8
IPhotoPreparer I6 | Prepare
IScreenHost I6 | ShowScreen
IWebBrowser I8 | Open
InverseBooleanConverter C18 | Convert,ConvertBack
Navigator C686 | AcceptTopmost,DismissTopmost,Dispose,ExitGame,OpenMatchExitConfirmation,ReturnToLogin,ShouldHoldGameExit,ShowEmailVerification,ShowLogin,ShowLoginAfterVerification,ShowLoginCode,ShowMainMenu,ShowRegistration
NoticeTone E9 | None,Error,Warning,Success
OneWayCall C33 | RunQuietly
PhotoDefect E10 | None,UnsupportedFile,TooLarge,TooManyPixels,Unreadable
PhotoDroppedEventArgs C15
PlayerNameConverter C23 | Convert,ConvertBack
PreparedPhoto R37 | Ready,Rejected
ReconnectionDelays C16 | Find
SceneBackdrop E8 | None,Entrance,MainMenu
ScreenView C64
SuspensionText C17 | DescribeEnd
TwoFactorCodeEntry C78 | CanReturnToEmail,ChooseEmailCodeButtonKey,ChooseMissingCodeKey,ChooseWrongCodeMessage,DescribeNotSent,IsWellFormed
TwoFactorCodeSource E7 | Authenticator,Email
TwoFactorCountdown C84 | DescribeTimeLeft,Dispose,MeasureTimeLeft,Refresh,Start,Stop
UiThread C20 | Run
ViewFactory C352 | CenterHorizontally,CenterVertically,ClearRows,CreateBoundButton,CreateBoundLabel,CreateBoundNotice,CreateBoundPlayerNameLabel,CreateBoundUntranslatedButton,CreateBoundUntranslatedLabel,CreateButton,CreateCenteredLines,CreateCloseButton,CreateLabel,CreateLoadFailure,+10
## Bastion.Client.Screens.Login
LoginCodeView C254 | FocusFirstField
LoginCodeViewModel C522 | Cancel,Dispose,SendEmailCode,UseAuthenticator,Verify
LoginView C446 | DismissTopmost,FocusFirstField
LoginViewModel C561 | AskToEnterAsGuest,CloseDialog,CloseOpenDialog,ConfirmGuestEntry,ExitGame,HasOpenDialog,LogIn,OpenRegistration,RetryLogIn,ShowAccountVerified,ShowSanction,ShowSessionEnded,ShowTooManyAttempts
ServerFailureDialogView C48
## Bastion.Client.Screens.MainMenu
FindMatchButton C171
ISearchChoiceStore I10 | LoadChoice,SaveChoice
LeaveSessionFooter C42
MainMenuView C1130 | AcceptTopmost,DismissTopmost
MainMenuViewModel C584 | CloseOngoingMatchDialog,ConnectNotifications,DismissNotice,Dispose,LeaveSession,ReportUnfinishedMatch,RestoreNotifications,ReturnFromMenu,ReturnToOngoingMatch,ShowMissedMatch,WatchOngoingMatch
MatchResumedEventArgs C16
MatchSearchPanel C145
MatchSearchStage E8 | Idle,Searching,MatchFound
MatchSearchViewModel C747 | CancelSearch,ClearConnectionStatus,ClearInRoomStatus,ConfirmChoice,ConfirmPresence,Dispose,OpenChoice,RefreshChoiceText,RestoreSearch,StartSearch
OngoingMatchCard C63
OngoingMatchDialogView C53
PresenceDialogView C52
RankedModes C85 | Describe,FormatChoice,ParseChoice,ToRankedMode,ToRoomMode
RejoinOutcome E9 | Unanswered,Resumed,MatchOver,SessionEnded
ReturningToMatchOverlay C35
SearchChoiceSheetView C89
SearchChoiceSheetViewModel C134 | Cancel,Close,GetChoice,IsTooSoonToAnswer,Open,SelectClock,SelectMode
SearchChoiceStore C83 | LoadChoice,SaveChoice
SearchStepOutcome E10 | Done,SessionEnded,ServerUnreachable,ConnectionLost,ServerFailed
## Bastion.Client.Screens.MainMenu.Chat
ChatChannelListView C168
ChatComposerViewModel C124
ChatPane E8 | List,Global,Private
ChatRejectionText C51 | Describe,DescribeInvalidMessage,DescribeMuteStatus
ChatTabView C34
ChatTabViewModel C328 | Dispose,Load,LoadConversations,OpenGlobal,OpenPrivate,RefreshPresence
ChatTimeText C86 | DescribeDay,DescribeLastActivity,FormatMoment,FormatTime,GetLocalDay,GetLocalToday
ConversationPartFactory C162 | CreateComposer,CreateGlobalChannelDetail,CreateGlobalChannelTitle,CreateHeader,CreateInputRow,CreateLoadFailure,CreateMessageList,CreateNoticeLabel,CreateWrappedLabel,ScrollToLatest
ConversationPresence R24 | CreateForNonFriend
ConversationRowView C106
ConversationRowViewModel C68 | ShowMessage,UpdateUnread
IFriendDirectory I12 | GetPresence
MessageRowViewModel C75 | Confirm,Fail
ModeratedChatViewModel C111 | ShowChatSanction
PartnerPresence E8 | NotFriend,Connected,Disconnected
## Bastion.Client.Screens.MainMenu.Chat.LobbyChat
ChatMessageRowView C121 | CreateReportableTemplate,CreateTemplate
ChatMessageRowViewModel C36 | CreatePending
LobbyChatView C154
LobbyChatViewModel C222 | CloseConversation,Dispose,LoadChannel,OpenConversation,SendMessage,UpdateReadingPosition
## Bastion.Client.Screens.MainMenu.Chat.PrivateChat
PrivateConversationView C151
PrivateConversationViewModel C383 | AddPartnerMessage,ApplyPresence,Close,IsShowing,Load,Open,SendMessage
PrivateMessageRowView C131 | CreateTemplate
PrivateMessageRowViewModel C40 | CreatePending,HasDayLabel
PrivateMessageSentEventArgs C21
## Bastion.Client.Screens.MainMenu.Friends
FriendCodeFooter C50
FriendRejectionText C31 | Describe
FriendsPanel C186
FriendsPanelViewModel C486 | Close,CloseAddFriend,CopyOwnCode,Dispose,GetPresence,LoadAll,LoadFriends,Open,OpenAddFriend,ReloadFriendsAndRequests,SelectTab
FriendsTab E8 | Friends,Requests,Chat
FriendshipNoticedEventArgs C16
## Bastion.Client.Screens.MainMenu.Friends.Requests
FriendRequestRowView C121
FriendRequestRowViewModel C52
FriendRequestToast C100
FriendRequestsView C100
FriendRequestsViewModel C407 | Accept,AcceptToast,AddReceivedRequest,Cancel,LoadRequests,Reject,RejectToast,ShowReceived,ShowSent
## Bastion.Client.Screens.MainMenu.Friends.Roster
ChallengeRequestedEventArgs C16
FriendActionsMenu C116
FriendActionsViewModel C237 | AskRemoval,CloseAll,ConfirmRemoval,OpenMenu,OpenRemoval,RequestChallenge,RequestMessage,RequestProfile
FriendListView C154
FriendRemovedEventArgs C15
FriendRowView C94
FriendRowViewModel C29
LastSeenText C44 | DescribeLastSeen
MessageRequestedEventArgs C16
RemoveFriendDialogView C96
## Bastion.Client.Screens.MainMenu.Friends.Search
AddFriendView C120
AddFriendViewModel C217 | Reset,SearchPlayers,SendRequest
FoundPlayerRowView C72
FoundPlayerRowViewModel C66 | ApplyOutcome,MarkRequestSent
## Bastion.Client.Screens.MainMenu.History
HistoryEmptyState E8 | None,NoMatches,NoFilteredMatches
HistoryText C109 | DescribeDetail,DescribeElo,DescribeEnd,DescribeMode,DescribeResult,DescribeRivals
MatchHistoryPanel C318
MatchHistoryRowView C125 | CreateTemplate
MatchHistoryRowViewModel C44
MatchHistoryViewModel C361 | ClearFilters,Close,GoToNextPage,GoToPreviousPage,Open,Reload,ReloadAfterReconnection,SelectEndReason,SelectGameMode
RivalOptionViewModel C37 | Show
RivalPickerView C56
RivalPickerViewModel C117 | Cancel,Choose,Close,Pick
## Bastion.Client.Screens.MainMenu.HowToPlay
HowToPlayCardFactory C79 | Create
HowToPlayLesson R5
HowToPlayLessons C105
HowToPlayPage R5
HowToPlayPanel C351
HowToPlayPictureView C44
HowToPlayText C42 | DescribeLessonNumber,DescribeNextLesson,DescribePageCount,DescribePageNumber
HowToPlayViewModel C209 | Close,GoBack,GoForward,GoToPreviousPage,Open,OpenLesson,ShowCatalog
## Bastion.Client.Screens.MainMenu.Leaderboard
LeaderboardPanel C410
LeaderboardRowView C138 | CreateTemplate
LeaderboardRowViewModel C125 | CreatePending,ShowPhoto
LeaderboardViewModel C440 | ClearSearch,Close,GoToNextPage,GoToPreviousPage,Open,Reload,ReloadAfterReconnection,RequestProfile,Search,SelectGameMode,SelectScope
## Bastion.Client.Screens.MainMenu.Profile
FriendRemovalRequestedEventArgs C16
LinkChipViewModel C104 | Hide,Show
ModeTileViewModel C83 | Hide,Show
OpenLinkDialogView C76
OpenLinkDialogViewModel C88 | Ask,Close,Confirm
OwnAvatarViewModel C106 | Load
PlayerCardActionsViewModel C407 | AcceptRequest,AddFriend,EndFriendship,Hide,RequestChallenge,RequestRemoval,Show
PlayerCardView C600
PlayerCardViewModel C572 | Close,EditProfile,Open,OpenFor,Reload,ReloadIfShowing
ProfilePhotoCache C78 | ReadPhoto
ProfileRequestedEventArgs C15
SharedMatchRowViewModel C93 | Hide,Show
## Bastion.Client.Screens.MainMenu.Rooms
JoinRoomDialogView C155
JoinRoomDialogViewModel C222 | AcceptCode,Cancel,Close,Dispose,Open,ShowError,ShowRejection
KickPlayerDialogView C67
PrivateRoomModes C67 | FindMode,GetBoardSize,GetName,GetProposedWalls,GetSeatCount
PrivateRoomPanel C427
PrivateRoomViewModel C1394 | AcceptOpenDialog,AskToKick,CancelKick,ChallengeFriend,CloseOpenDialog,ConfirmKick,ConfirmSheet,CopyCode,DismissNotice,DismissSettingsNotice,Dispose,JoinWithCode,Leave,OpenChangeSheet,+6
RoomChip C36 | Create
RoomCodeBoxes C75 | HighlightBox,ShowCode
RoomNoticeStrip C52
RoomRejectionText C42 | Describe,DescribeJoin
RoomSeatCard C288
RoomSeatViewModel C175 | ShowFree,ShowInvitee,ShowMember,ShowPhoto
## Bastion.Client.Screens.MainMenu.Rooms.Invitations
InvitationAcceptedEventArgs C16
ReceivedInvitation R6
RoomInvitationRejectionText C40 | CountWholeSeconds,Describe
RoomInvitationToast C122
RoomInvitationViewModel C399 | Accept,Decline,Dismiss,Dispose
## Bastion.Client.Screens.MainMenu.Rooms.Settings
OptionCardFactory C104 | CreateClockButton,CreateModeCard,CreateRow
RoomClockOptionViewModel C27
RoomModeOptionViewModel C58 | ShowMemberCount
RoomSettingsSheetView C223
RoomSettingsSheetViewModel C282 | Cancel,Close,DecreaseWalls,GetOptions,IncreaseWalls,OpenToChallenge,OpenToCreate,OpenToEdit,SelectClock,SelectMode,ShowError
RoomSheetPurpose E8 | Create,Edit,Challenge
## Bastion.Client.Screens.MainMenu.Security
TwoFactorSettingsDialogView C351
TwoFactorSettingsStep E8 | Overview,Password,Code
TwoFactorSettingsViewModel C918 | BeginChange,Cancel,ClearNotice,Close,ConfirmCode,ConfirmPassword,Dispose,Open,RetryStatus,SendEmailCode,UseAuthenticator
## Bastion.Client.Screens.MainMenu.Settings
IconChoiceViewModel C22
LanguageSettingsViewModel C166 | ChangeLanguage,Refresh,SaveInAccount
LinkSlotViewModel C66 | Empty,TakeLinkFrom
PasswordChangeDialogView C250
PasswordChangeViewModel C365 | Cancel,Close,Open,Save
PasswordChangedEventArgs C13
PhotoChange E8 | None,NewPhoto,Removal
ProfileEditDialogView C484
ProfileEditStage E9 | Loading,LoadFailed,Editing,Saving
ProfileEditViewModel C705 | AddLink,Cancel,Close,Confirm,Discard,Dispose,KeepEditing,Open,RemoveLink,RemovePhoto,Save,SelectIcon
ProfilePhotoViewModel C238 | DiscardChanges,SaveChanges,ShowSavedPhoto,UseIcon,UsePhotoFile
SettingsPanel C475
SettingsSection E7 | Account,Language
SettingsViewModel C344 | AskToLogOut,BeginTwoFactorChange,CancelLogOut,Close,CloseOpenDialog,ConfirmLogOut,Dispose,Open,OpenPasswordChange,OpenProfileEdit,SelectSection
## Bastion.Client.Screens.Matches
BoardInputGate C33 | CanReachBoard,TrackDialogs
BoardPawn R20
JoinedMatch R50 | FindOwnParticipant,GetBoardSize,GetOwnTurnOrder,IsJoinedMatch,IsOwnParticipant
JoinedMatchViewModelSet R45
MatchChatPanel C97
MatchChatViewModel C162 | Dispose,SendMessage
MatchPlayViewModel C899 | ApplyRejoinedMatch,BuildBoard,CanPlaceWall,ClearNotice,ClearSelection,DescribeWallRejection,Dispose,EndSession,GetRemainingClock,GetRemainingWalls,GoOffline,IsWallTurn,PlaceWall,RequestState,+1
MatchPlayerViewModel C174 | HideTurn,MarkLeft,ShowClock,ShowConnection,ShowDrawOffer,ShowTurn,ShowWalls
MatchPlayersPanel C207
MatchRejoinedEventArgs C16
MatchScreenText C65 | FormatClock,FormatElapsed,FormatElo,FormatMode,FormatWallCount
MatchView C300 | AcceptTopmost,DismissTopmost
MatchViewModel C310 | Dispose,FollowConnection,FollowDraw,OpenExitConfirmation
## Bastion.Client.Screens.Matches.Abandonment
AbandonConfirmDialogView C117
AbandonmentPreviewTone E8 | Waiting,Loss,Information
AbandonmentText C70 | DescribeConsequence,DescribePendingConsequence,FormatEloChange
MatchAbandonmentViewModel C476 | AbandonMatch,CancelConfirmation,ConfirmAbandonment,Dispose,OpenConfirmation,OpenExitConfirmation
PlayerLeftEventArgs C19
## Bastion.Client.Screens.Matches.Closure
MatchEndDialogView C266
MatchEndRow R16
MatchEndText C192 | DescribeDisconnectionVerdict,DescribeMatchGoesOn,DescribeOwnReason,DescribeResult,DescribeRivalReason,DescribeTitle,FormatEloChange,FormatEloTransition,FormatPlace,FormatSummary
MatchEndViewModel C361 | Dispose,FollowConnection,RequestReturnToMenu,RequestSearchAgain
## Bastion.Client.Screens.Matches.Connection
ConnectionToast C56
ConnectionToastTone E7 | Success,Information
LostConnectionOverlay C54
MatchConnectionViewModel C720 | CatchUpOnEntry,Dispose,EnsureConnected,GetTimeAway,GoToMenu,IsAway,ReconnectNow,RefreshMatch,TrackRejoinedPlayers,WasAwayAtEnd
MatchTakenOverDialogView C34
RivalAwayCard C115
## Bastion.Client.Screens.Matches.Draws
DrawOfferCard C107
DrawRequest E8 | None,Offer,Answer
DrawToast C38
MatchDrawViewModel C533 | AcceptDraw,Dispose,OfferDraw,RejectDraw
## Bastion.Client.Screens.Matches.Scene
BoardScene C334 | Dispose,Draw,FindGrooveUnderCursor,FindSquareUnderCursor
BoardSceneLayout C169 | FindCoordinates,FindGroove,GetCameraPosition,GetCellCenter,GetGoalMeshName,GetWallTransform,IsGoalMesh,IsPawnHit
BoxFace R5
EntranceScene C211 | Dispose,Draw,DrawStill
FloatingPiece R5
PawnGlide C51 | Locate,Reset
SceneCamera R5
SceneModel C84 | DrawMesh,TintMesh
SceneModelCatalog C33
WallMesh C68 | Draw
~struct R5
## Bastion.Client.Screens.Matches.Versus
VersusPlayer C45 | ShowPhoto
VersusView C115
VersusViewModel C154 | Dispose,ShowPhotos,SkipCountdown
## Bastion.Client.Screens.Matches.Walls
MatchWallTranslator C46 | ToPlacedWallOrientation,ToRejectionReason,ToWallOrientation
WallControlsPanel C123
WallPlacementViewModel C230 | Cancel,ChooseGroove,ClearHover,Confirm,Dispose,HoverGroove,Rotate,Start
WallRejectionText C29 | Describe
## Bastion.Client.Screens.Registration
EmailVerificationView C263 | DismissTopmost,FocusFirstField
EmailVerificationViewModel C395 | CloseDialog,ResendCode,RetryRequest,Verify,VerifyLater
PendingAccount C21
RegistrationStep E11 | BirthDate,Nickname,Email,Password,Terms,Review
RegistrationView C748 | DismissTopmost,FocusFirstField
RegistrationViewModel C1004 | AskToDiscardRegistration,ChangeAnswer,CloseEmailInUseDialog,CloseOpenDialog,CloseServerFailureDialog,CreateAccount,DiscardRegistration,GoBack,GoForward,HasOpenDialog,KeepEditing,LogInInstead,PickNicknameSuggestion,RetryCreateAccount,+2
## Bastion.Client.Screens.Reports
ReportDialogView C237
ReportDialogViewModel C361 | AcknowledgeAnswer,Close,OpenFromFriends,OpenFromLobbyChat,OpenFromMatch,OpenFromProfile,OpenFromRoom,SelectReason,Send
ReportEvidence R3
ReportReasonOptionViewModel C30
## Bastion.Client.Theme
AvatarTextures C105 | GetIcon,GetPhoto,Initialize
ButtonLook R38
ButtonLookCatalog C81
ButtonSkin C127 | CreateAndAttach,ShowState
CardSkin C42 | Apply
CheckBoxSkin C112 | CreateAndAttach,ShowState
DialogMetrics C17
EntranceArt C49 | CreateLogo,Initialize
EntranceBackdrop C47 | Apply
EntranceMetrics C8
FieldSkin C101 | CreateAndAttach,ShowState
FontCatalog C9
HowToPlayArt C37 | GetPicture,Initialize
HowToPlayPicture E16 | GoalRow,OneStep,WallGroove,StandingWall,CrossedWalls,Jump,TrappedPawn,StepCount,Detour,WallSupply,FourPlayers
IconCatalog C104 | GetSocialNetwork,Initialize
InteractionStates E14 | None,Hovered,Pressed,Focused,Disabled,Checked
InteractiveSkin C74 | ShowState
MenuBackdrop C47 | Apply
Palette C155 | GetPawnColor
PanelMetrics C17
PickerSkin C107 | CreateAndAttach,ShowState
QrCodeTextureFactory C56 | Create,Initialize
RecentPhotoCache C66 | GetPhoto
ScreenMetrics C12
ScrollBarSkin C27 | ApplyTo
ShapeFactory C107 | CreateAvatar,CreateCircle,CreateHalo,CreateRaisedSurface,CreateRounded,HideDefaultParts,InsertBehindContent
SkinState C22 | Show
TextStyle R53 | ApplyTo,CreateFixedWidthLabel
TextStyleCatalog C220
TextureFiles C17 | Load
ThemeInitializer C44 | Initialize
## Bastion.Contracts
EndpointCatalog C51 | CreateAddress,IsRegisteredPort
## Bastion.Contracts.Accounts
AccountRestrictedFault C17
AuthenticatorAnswer C13
EmailCodeAnswer C13
EmailCodeNotSentFault C13
EmailCodeNotSentReason E13 | TooSoon,DeliveryFailed
InvalidVerificationFault C6
RestrictionReason E22 | Locked,Pending,Suspended,Banned,TooManyAttempts
## Bastion.Contracts.Accounts.Login
ClientDevice C13
GuestEntryRejectedFault C10
IAccountService I164 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,EnterAsGuest,LogIn,SendLoginEmailCode
InvalidCredentialsFault C6
LoginCodeRejectedFault C13
LoginCodeRejectionReason E16 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
OutdatedClientFault C10
PlayerCredentials C13
PlayerSession C19
TwoFactorRequiredFault C14
## Bastion.Contracts.Accounts.Settings
IAccountSettingsService I71 | ChangePassword,ChangePreferredLanguage,LogOut
PasswordChangeForm C13
PasswordChangeRejectedFault C10
PasswordChangeRejectionReason E19 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
UnsupportedLanguageFault C6
## Bastion.Contracts.Accounts.TwoFactor
ITwoFactorService I228 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
IssuedVerification C14
TwoFactorRejectedFault C13
TwoFactorRejectionReason E28 | WrongCode,AttemptsExhausted,CodeAlreadyUsed,WrongPassword,AlreadyEnabled,AlreadyDisabled,GuestAccount
TwoFactorSetup C20
## Bastion.Contracts.Chat
ChatChannelForbiddenFault C6
ChatMessageReceipt C14
ChatMessageRejectedFault C14
ChatRejectionReason E25 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatService I78 | OpenLobbyChat,SendChatMessage,SendMatchChatMessage
LobbyChatLog C20
LobbyChatMessage C23
## Bastion.Contracts.Friends
FriendList C17
FriendListEntry C20
FriendRequestEntry C20
FriendRequestList C17
FriendRequestResult E13 | RequestSent,FriendshipStarted
FriendshipRejectedFault C10
FriendshipRejectionReason E34 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends,GuestAccount
IFriendshipService I161 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
PlayerRelationship E22 | NotRelated,RequestSent,RequestReceived,Friends,Self
PlayerSearchEntry C16
PresenceState E13 | Connected,Disconnected
## Bastion.Contracts.Leaderboards
ILeaderboardService I65 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardEntry C30
LeaderboardGameMode E16 | Classic,FourPlayers,Quick
LeaderboardPage C22
LeaderboardRejectedFault C10
LeaderboardRejectionReason E16 | GuestAccount,MissingQuery,GameModeUnavailable
LeaderboardScope E13 | Global,Friends
LeaderboardSearchTerm C13
LeaderboardSelection C16
## Bastion.Contracts.MatchHistory
IMatchHistoryService I31 | ListMatchHistory
MatchHistoryEndFilter E22 | Any,Goal,Timeout,Draw,Abandonment
MatchHistoryEntry C42
MatchHistoryModeFilter E19 | Any,Classic,FourPlayers,Quick
MatchHistoryPage C16
MatchHistoryRejectedFault C10
MatchHistoryRejectionReason E13 | InvalidSelection,GuestAccount
MatchHistoryRival C13
MatchHistorySelection C16
## Bastion.Contracts.Matches
AbandonmentPreview C22
DrawNotPendingFault C6
DrawOfferRejectedFault C13
DrawOfferRejectionReason E16 | NotTwoPlayers,AlreadyOffered,TooSoon
IMatchService I239 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw,ResumeMatch
IllegalMoveFault C6
IllegalWallFault C13
MatchEndReason E25 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
MatchNotJoinedFault C6
MatchSnapshot C50
NotYourTurnFault C13
OngoingMatch C16
ParticipationResult E16 | Won,Lost,Draw
PawnMove C16
SnapshotMove C22
SnapshotPlayer C37
WallOrientation E13 | Horizontal,Vertical
WallPlacement C19
WallRejectionReason E19 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Contracts.Matchmaking
IMatchmakingService I59 | CancelSearch,ConfirmPresence,StartSearch
SearchGameMode E16 | Classic,FourPlayers,Quick
SearchOptions C13
SearchRejectedFault C10
SearchRejectionReason E22 | NotificationsUnavailable,UnfinishedMatch,InRoom,GuestAccount,InvalidOptions
## Bastion.Contracts.Notifications
INotificationCallback I18 | Notify
Notification C40
SanctionAppliedNotification C14
SanctionAppliedScope E13 | Chat,Account
## Bastion.Contracts.Notifications.Chat
ChatMessageNotification C16
MatchChatMessageNotification C19
PrivateMessageNotification C19
## Bastion.Contracts.Notifications.Friends
FriendPresenceNotification C21
FriendRequestNotification C17
FriendshipStartedNotification C13
## Bastion.Contracts.Notifications.Matches
DrawOfferExpiredNotification C10
DrawOfferedNotification C13
DrawRejectedNotification C10
MatchEndedNotification C29
MatchStanding C29
MatchTakenOverNotification C6
OpponentDisconnectedNotification C13
OpponentReconnectedNotification C13
ParticipationEndedNotification C38
PawnMovedNotification C28
WallPlacedNotification C32
## Bastion.Contracts.Notifications.Matchmaking
MatchFoundNotification C22
MatchFoundParticipant C22
PresenceRequestedNotification C11
SearchEndedNotification C10
SearchEndedReason E13 | PresenceExpired,MatchCreationFailed
## Bastion.Contracts.Notifications.Rooms
RoomClosedNotification C13
RoomClosedReason E16 | HostLeft,Kicked,Idle
RoomInvitationEndReason E19 | Declined,Expired,Withdrawn,Accepted
RoomInvitationEndedNotification C16
RoomInvitationNotification C17
RoomUpdatedNotification C11
## Bastion.Contracts.PrivateChat
ConversationEntry C22
IConversationService I101 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateChatMessage C20
PrivateConversationLog C26
## Bastion.Contracts.Profiles
HeadToHeadResult E16 | ViewerWon,ShownPlayerWon,Draw
IProfileService I128 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
PlayerProfileCard C44
ProfileContent C16
ProfileModeRecord C23
ProfileRejectedFault C13
ProfileRejectionReason E28 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
SharedMatchEntry C22
## Bastion.Contracts.Registrations
EmailVerificationRejectedFault C10
EmailVerificationRejectionReason E13 | Invalid,Expired
EmailVerificationResendThrottledFault C10
IRegistrationService I91 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
NicknameAvailability E19 | Available,Invalid,NotAllowed,InUse
NicknameCheckResult C13
RegistrationField E25 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
RegistrationForm C29
RegistrationRejectedFault C19
RegistrationRejectionReason E22 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
VerificationCodeDelivery E13 | Sent,NotSent
## Bastion.Contracts.Reports
IReportService I34 | ReportPlayer
PlayerReportForm C22
PlayerReportReason E22 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
ReportRejectedFault C13
ReportRejectionReason E25 | GuestAccount,InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
## Bastion.Contracts.Rooms
FriendChallenge C13
IRoomInvitationService I78 | AcceptInvitation,DeclineInvitation,InviteFriend
IRoomService I154 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
OwnRoomResult C13
RoomGameMode E16 | Classic,FourPlayers,Quick
RoomInvitationRejectedFault C13
RoomInvitationRejectionReason E31 | GuestAccount,NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
RoomInviteeState C19
RoomMemberState C28
RoomOptions C16
RoomRejectedFault C13
RoomRejectionReason E55 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidOptions,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable,GuestAccount
RoomState C25
## Bastion.Contracts.Sessions
ConnectionSignal C13
ISessionService I29 | KeepAlive,Subscribe
InvalidSessionFault C6
## Bastion.Domain.Accounts
Account C423 | Activate,ApplySanction,CancelTwoFactorSetup,ChangeIcon,ChangePassword,ChangePhoto,ChangePreferredLanguage,ClearFailedTwoFactorCodes,CreateGuest,DisableTwoFactor,EnableTwoFactor,GetRemainingEmailCodeSeconds,GetRemainingLockMinutes,GetRemainingResendSeconds,+15
AccountPolicy C73 | IsSupportedLanguage,IsValidEmail,IsValidLoginIdentifier,IsValidNickname
AccountStatus E10 | Pending,Active,Suspended,Banned,Deleted
AccountType E7 | Registered,Guest
AgePolicy C21 | IsOldEnough,IsUnderAgeLimit
AuthenticatorCodePolicy C26 | IsWellFormedCode,RemoveSpaces
GuestPolicy C66 | CreateNickname,GetRemainingWaitMinutes,IsGuestNickname,ReadGuestNumber
LockoutPolicy C30 | GetLockDuration
NewPlayerAccount C18
NicknameFilter C99 | HasBannedTerm
NicknameSuggestionPolicy C33 | ListCandidates
PasswordPolicy C68 | FindShortfalls
PasswordShortfalls E13 | None,TooShort,TooFewCharacterGroups,ContainsNickname,ContainsEmail
TermsAcceptance R19
TermsOfUse C6
VerificationCode C137 | GetRemainingAttempts,Invalidate,IsCodeHashCorrect,IsExpiredAt,IsUsableAt,IssueEmailCode,IssueForRegistration,MarkUsed,RecordFailedAttempt
VerificationCodePolicy C31 | IsValid
VerificationPurpose E8 | Registration,TwoFactor,EmailCode
VerificationStatus E8 | Pending,Used,Invalidated
## Bastion.Domain.Auditing
AccessAttempt R23
AccessLog C46
AccessLogResult E33 | LoginSucceeded,AccountNotFound,AccountLocked,WrongPassword,AccountPending,AccountSanctioned,TwoFactorFailed,LoginAbandoned,TwoFactorEnabled,TwoFactorDisabled,RegistrationSucceeded,RegistrationRejected,RegistrationMailFailed,AccountVerified,PasswordChanged,VoluntaryLogout,GuestCreated,LoginEmailCodeSent,LoginEmailCodeNotSent,LoginEmailCodeRejected,LoginSucceededByEmail,RemovalEmailCodeSent,RemovalEmailCodeNotSent,RemovalEmailCodeRejected,TwoFactorDisabledByEmail,SessionExpired,ClientOutdated,PasswordChangeRejected
## Bastion.Domain.Chat
ChatPolicy C20 | IsValidMessage
ChatWordFilter C60 | HasBannedTerm
MatchChatSubmission R18
Message C87 | CreateForMatch,CreatePrivate,GetPartnerId,IsSentBy,MarkRead
MessageChannel E7 | Match,Friends
MessageRoute R3
## Bastion.Domain.Common
Lookup C33 | Found,FromNullable,Missing
Lookup C57 | GetValue
## Bastion.Domain.Friends
FriendCodePolicy C49 | Format,IsValid,Normalize
FriendRequest C45 | GetExpirationTime,IsExpiredAt,IsSentBy
Friendship C30
FriendshipPolicy C7
## Bastion.Domain.GameModes
GameMode C16
GameModeCode E8 | Classic,FourPlayers,Quick
## Bastion.Domain.Matches
AbandonmentPreview R14
Match C1032 | Abandon,AcceptDraw,BuildBoard,CanBeAbandonedBy,CanBeRated,CountActivePlayers,CountMovesBeforeNextDrawOffer,Disconnect,ExpireClock,FindDecidedFinalElo,FindDrawOfferRejection,FindWallRejection,ForgivePause,GetNextMoveNumber,+25
MatchClockPolicy C19 | IsOfferedClock
MatchClosurePolicy C27 | GetRetryDelay
MatchConnectionPolicy C13
MatchEndReason E11 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
MatchEntrant R3
MatchFormat R22
MatchStatus E7 | InProgress,Finished
MatchType E7 | Ranked,Private
Participation C204 | GetPawnSymbol,HasEloChange,HasEnded,HasEndedByDisconnection,HasStayedAway,HasWallsLeft
ParticipationResult E8 | Won,Lost,Draw
PawnSymbol E9 | Blue,Red,Green,Yellow
## Bastion.Domain.Matches.Boards
Board R106 | CopyWithWall,GetPawnCoordinates,HasWall,IsOccupied,IsStepOpen,ListTurnOrders
BoardCoordinates R3
BoardLayout C127 | FindSquare,GetLastIndex,GetStartingCoordinates,GetStartingSquare,IsGoal,IsInside,ParseSquare,ToSquare
BoardStep R47 | Advance,GetOpposite,IsBetweenRows
PathPolicy C59 | HasPathToGoal,MeasureShortestPath
## Bastion.Domain.Matches.Draws
DrawOffer C63 | IsPending
DrawOfferOutcome E7 | Offered,Agreed
DrawOfferRejection R3
DrawOfferRejectionReason E8 | NotTwoPlayers,AlreadyOffered,TooSoon
DrawOfferStatus E9 | Pending,Accepted,Rejected,Expired
MatchDrawPolicy C6
## Bastion.Domain.Matches.HeadToHead
HeadToHeadOutcome E8 | FirstPlayerWon,SecondPlayerWon,Draw
HeadToHeadPolicy C47 | Decide
HeadToHeadScore R32 | Tally
HeadToHeadStanding R14
## Bastion.Domain.Matches.Moves
Move C78 | GetDestination,GetWall
MoveTiming R5
MoveType E7 | PawnMove,Wall
PawnMove R22
PawnMovePolicy C68 | ListReachableSquares
TurnPolicy C22 | CanPlay
## Bastion.Domain.Matches.Walls
Wall R19
WallOrientation E7 | Horizontal,Vertical
WallPlacement R21
WallPolicy C106 | FindRejection,HasRoomForWall,IsGrooveOnBoard
WallRejection R3
WallRejectionReason E9 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Domain.Matchmaking
MatchSearch C144 | CanFace,ConfirmPresence,HasPresenceExpired,HasUsedUpPairings,IsAwaitingPresence,IsPaired,IsSearching,Pair,ReturnToQueue,ShouldStartPresenceCheck,StartPresenceCheck,UndoPairing
MatchmakingPolicy C35 | GetEloWindow,GetPlayersPerMatch
SearchChoice R23 | IsValid
SearchStatus E8 | Searching,AwaitingPresence,Paired
## Bastion.Domain.Moderation
BannedWord C15
BannedWordScope E8 | Nickname,Chat,Both
ModerationAction E7 | SanctionApplied,SuspensionLifted
ModerationLogEntry C32
Report C56 | Attend
ReportPolicy C58 | GetRemainingWaitMinutes,HasReachedLimit,IsStrikeReached,IsValidDescription
ReportReason E10 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
ReportStatus E7 | Pending,Attended
ReportSubmission R21 | HasEvidence
Sanction C77 | ForStrike,IsInEffectAt,IsPermanent
SanctionScope E7 | Account,Chat
StrikePolicy C41 | GetDuration,GetScope,GetStrikeNumber,IsPermanent
## Bastion.Domain.Profiles
LinkDefect E9 | NotWebAddress,TooLong,UnlistedNetwork,NotProfileLink
PngChecksum C53 | Calculate
PngChunks C84 | GetData,GetDataStart,GetEndStart,GetHeaderStart,GetSignature,HasHeaderFirst,HasType,IsData,IsEnd,IsWhole,SkipFirst
PngPhotoContent C136 | ReadPixels,Write
ProfileAvatar R20
ProfilePhotoPolicy C77 | CreateFileName,IsValidFileName,IsValidPhoto,Rebuild,ToPhotoId
ProfilePolicy C79 | CompleteLink,FindLinkDefect,IsPredefinedIcon
SocialLink C32
SocialNetwork E12 | Facebook,Instagram,Kick,TikTok,Twitch,X,YouTube
SocialNetworkCatalog C279 | FindNetwork,ReadProfileAddress,ReadProfileLink
SocialProfileLink R24
## Bastion.Domain.Rooms
FailedCodeAttemptHistory C58 | Forgive,GetRetryDelay,HasAttempts,IsLimitReached,Record
Room C109 | ChangeSettings,Close,FinishMatch,Open,StartMatch
RoomIdentity R18
RoomInvitation C29 | GetRemainingTime,IsExpiredAt
RoomMember C54 | HasUsedUpGrace
RoomOpening R21
RoomPolicy C53 | IsValidClock,IsValidCode,IsValidWallCount,NormalizeCode
RoomSettings R29 | IsValid
RoomStatus E8 | Open,InMatch,Closed
WaitingRoom C366 | Admit,AdmitInvitee,BeginStart,CanSeatAllMembers,CancelStart,ChangeSettings,FindDepartedAccountId,FindInvitation,FindMember,HasInvited,HasKicked,Invite,IsAway,IsFull,+15
## Bastion.Domain.Sessions
ClientConnection R27
ClientVersionPolicy C20 | IsSupported
Session C79 | Close,Expire,IsActiveAt
SessionCloseReason E9 | VoluntaryLogout,CredentialsChanged,Sanction,Expired
## Bastion.Domain.Statistics
EloDuel R16
EloPolicy C66 | CalculateFinalElo
ModeStatistic C64 | RecordAbandonment,RecordMatch,StartFor
RankingPolicy C20 | CountMissingMatches,IsQualified
## Bastion.Domain.Text
TextPattern C19 | Create
## Bastion.Logging
SafeExceptionRenderer C211 | RenderObject
## Bastion.Server.Adapters
AdaptersRegistration C127 | AddBastionAdapters,AddBastionMail,AddBastionProfilePhotos,AddBastionVerificationCodes
## Bastion.Server.Adapters.Friends
FriendCodeGenerator C13 | CreateCode
## Bastion.Server.Adapters.Mail
FolderVerificationEmailSender C60 | Send
MailDeliveryMode E7 | Smtp,Folder
MailSettings C64 | Validate
SmtpVerificationEmailSender C160 | Send
VerificationEmailComposer C88 | Compose
## Bastion.Server.Adapters.Matchmaking
TurnOrderShuffler C17 | ShuffleTurnOrder
## Bastion.Server.Adapters.Persistence
ActivePlayerQuery C18 | FilterActivePlayers
BastionDbContext C76 | RunDeleteProcedure
DatabaseFailureTranslator C36 | Run
DeletedRowCount C6
NewContextRunner C36 | Run
UnitOfWork C202 | DiscardChanges,RunInTransaction,SaveChanges
## Bastion.Server.Adapters.Persistence.Configurations
AccessLogConfiguration C24 | Configure
AccountConfiguration C51 | Configure
BannedWordConfiguration C23 | Configure
DrawOfferConfiguration C20 | Configure
EnumColumnMapping C39 | HasUpperSnakeCaseConversion
FriendRequestConfiguration C31 | Configure
FriendshipConfiguration C22 | Configure
GameModeConfiguration C21 | Configure
MatchConfiguration C39 | Configure
MessageConfiguration C25 | Configure
ModeStatisticConfiguration C17 | Configure
ModerationLogEntryConfiguration C24 | Configure
MoveConfiguration C30 | Configure
ParticipationConfiguration C26 | Configure
ReportConfiguration C24 | Configure
RoomConfiguration C26 | Configure
SanctionConfiguration C25 | Configure
SessionConfiguration C31 | Configure
SocialLinkConfiguration C18 | Configure
VerificationCodeConfiguration C28 | Configure
## Bastion.Server.Adapters.Persistence.Conversions
UpperSnakeCaseEnumConverter C43
## Bastion.Server.Adapters.Persistence.Repositories
AccessLogRepository C38 | Add,ListGuestEntryTimesAfter
AccountRepository C174 | Add,FindById,FindByLoginIdentifier,FindByNickname,FindPlayerIdentity,FindPlayerIdentityByFriendCode,IsEmailTaken,IsFriendCodeTaken,IsNicknameTaken,ListPlayerIdentities,LockAndReload,LockForUpdate,SearchPlayerIdentities,TakeNextGuestNumber
BannedWordRepository C36 | ListChatTerms,ListNicknameTerms
FriendRequestRepository C123 | Add,FindBetween,ListInvolving,ListReceived,ListSent,Remove
FriendshipRepository C76 | Add,ListFriendAccountIds,ListFriends,Remove
GameModeRepository C46 | ListActiveGameModeIds,ListActiveGameModes,ListGameModes
MatchRepository C469 | FindAccountIdsWithUnfinishedParticipation,FindActiveGameMode,FindEloRating,FindEloRatingsByAccountId,FindGameMode,FindMatch,FindMatchIdsWithAbsentPlayer,FindMatchIdsWithRunOutClock,FindMatchesInProgress,FindMissedMatchId,FindModeStatistics,FindNicknames,FindUnfinishedMatchId,HasUnfinishedParticipation,+9
MessageRepository C93 | Add,CountUnreadByAuthor,ListConversation,ListLatestPerPartner,MarkRead
ModeStatisticRepository C103 | Add,CountQualified,CountQualifiedAhead,ListByAccount,ListQualifiedPage
ModerationLogRepository C24 | Add
PlayedMatchRepository C203 | CountFinished,ListFinishedPage,ListSharedFinished
ReportRepository C73 | Add,HasDuplicate,IsMatchParticipant,ListPending,ListSubmissionTimes
RoomRepository C144 | AddRoom,ChangeRoomSettings,CloseOpenRooms,CloseRoom,IsCodeTaken,IsRoomInMatch,SaveRoomMatch
SanctionRepository C50 | Add,CountReceived,ListAccountSanctions,ListChatSanctions
SessionRepository C58 | Add,FindByTokenHash,IsOpen,ListExpired,ListOpen
SocialLinkRepository C51 | Add,ListUrlsByAccount,RemoveAll
VerificationCodeRepository C49 | Add,FindPending,ListPending
## Bastion.Server.Adapters.Profiles
ProfilePhotoFolder C113 | Delete,Read,Write
ProfilePhotoSettings C18
## Bastion.Server.Adapters.Rooms
RoomCodeGenerator C13 | CreateCode
## Bastion.Server.Adapters.Security
AesGcmSecretProtector C56 | Protect,Unprotect
Base32Encoder C42 | Encode
ISecretProtector I8 | Protect,Unprotect
PasswordHasher C62 | HashNewPassword,IsPasswordCorrect,SimulatePasswordCheck
SessionTokenGenerator C29 | Generate,Hash
TotpTwoFactorProvider C123 | CreateKey,FindMatchingTimeStep
VerificationCodeGenerator C42 | Generate,Hash
## Bastion.Server.Application.Accounts
AccountRestrictedException C48 | ForLockStarted,ForLockedAccount,ForSuspension
AccountRestriction E10 | Locked,Pending,Suspended,Banned,TooManyAttempts
AccountUniqueField E8 | Nickname,Email,FriendCode
DuplicateAccountFieldException C14
IAccountRepository I36 | Add,FindById,FindByLoginIdentifier,FindByNickname,FindPlayerIdentity,FindPlayerIdentityByFriendCode,IsEmailTaken,IsFriendCodeTaken,IsNicknameTaken,ListPlayerIdentities,LockAndReload,LockForUpdate,SearchPlayerIdentities,TakeNextGuestNumber
IVerificationCodeRepository I14 | Add,FindPending,ListPending
LoggedInPlayer C25
PlayerIdentity R39 | FromAccount
SessionAttempt R23
## Bastion.Server.Application.Accounts.Guests
GuestEntryRejectedException C14
GuestEntryService C125 | EnterAsGuest
IGuestEntryService I42 | EnterAsGuest
## Bastion.Server.Application.Accounts.Languages
IPreferredLanguageService I24 | ChangePreferredLanguage
PreferredLanguageService C45 | ChangePreferredLanguage
UnsupportedLanguageException C14
## Bastion.Server.Application.Accounts.Login
ClientVersionCheck C31 | RequireSupported
ILoginService I136 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,LogIn,SendEmailCode
InvalidCredentialsException C23
LoginService C307 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,LogIn,SendEmailCode
OutdatedClientException C16
TwoFactorRequiredException C17
## Bastion.Server.Application.Accounts.Passwords
IPasswordChangeService I39 | ChangePassword
IPasswordVerifier I8 | CheckPassword
PasswordAttempt C23
PasswordChange R19
PasswordChangeRejectedException C14
PasswordChangeRejection E9 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
PasswordChangeService C209 | ChangePassword
PasswordLock C22 | Acquire
PasswordUse E7 | LogIn,AccountSettings
PasswordVerdict E9 | Accepted,WrongPassword,LockStarted,AccountLocked
PasswordVerifier C128 | CheckPassword
## Bastion.Server.Application.Accounts.TwoFactor
AuthenticatorCodeUse E7 | LogIn,AccountSettings
AuthenticatorSetup R23
EmailCodeNotSentException C26
EmailCodeNotSentReason E7 | TooSoon,DeliveryFailed
EmailCodeUse E7 | LogIn,TwoFactorRemoval
EnteredAuthenticatorCode C21
EnteredEmailCode C22
ITwoFactorSettingsService I215 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
ITwoFactorVerifier I23 | Cancel,FindPending,SendEmailCode,Start,StartSetup,Verify,VerifyEmailCode
InvalidVerificationException C23
PendingVerification R18
RejectedCode C28
RequestedEmailCode C18
TwoFactorCodeRejectedException C21
TwoFactorCodeRejection E8 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
TwoFactorRejectedException C14
TwoFactorRejection E8 | WrongPassword,AlreadyEnabled,AlreadyDisabled
TwoFactorSettingsService C269 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorVerifier C469 | Cancel,FindPending,SendEmailCode,Start,StartSetup,Verify,VerifyEmailCode
VerificationAnswer C34 | Equals,GetHashCode
## Bastion.Server.Application.Auditing
IAccessLogRepository I12 | Add,ListGuestEntryTimesAfter
## Bastion.Server.Application.Chat
ChatLine R23
ChatMessageRejectedException C24
ChatModerator C52 | FindMuteStatus,ScreenMessage
ChatMuteStatus R29 | FromSanctionsInEffect
ChatRateLimiter C41 | TryAllowMessage
ChatRejection E11 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatModerator I10 | FindMuteStatus,ScreenMessage
IChatRateLimiter I8 | TryAllowMessage
PostedChatLine R18
## Bastion.Server.Application.Chat.LobbyChat
ChatHistoryEntry R18
IChatBroadcaster I8 | Broadcast,CountListeners
ILobbyChatRoom I12 | CountListeners,ListRecent,Post
ILobbyChatService I43 | OpenLobbyChat,SendMessage
LobbyChatHistory R26
LobbyChatRoom C59 | CountListeners,ListRecent,Post
LobbyChatService C64 | OpenLobbyChat,SendMessage
## Bastion.Server.Application.Chat.MatchChat
ChatChannelForbiddenException C23
IMatchChatNotifier I8 | NotifyMatchChatMessage
IMatchChatService I33 | SendMessage
MatchChatService C76 | SendMessage
## Bastion.Server.Application.Common
ConcurrentChangeException C23
ConcurrentChangeRetry C38 | Run
IConcurrentChangeRetry I8 | Run
IUnitOfWork I54 | DiscardChanges,RunInTransaction,SaveChanges
## Bastion.Server.Application.Friends
FriendshipRejectedException C14
FriendshipRejection E13 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends
IFriendNotifier I15 | NotifyFriendshipRequested,NotifyFriendshipStarted,NotifyPresenceChanged
IFriendRequestRepository I21 | Add,FindBetween,ListInvolving,ListReceived,ListSent,Remove
IFriendshipRepository I16 | Add,ListFriendAccountIds,ListFriends,Remove
## Bastion.Server.Application.Friends.Presence
FriendPresence E7 | Connected,Disconnected
FriendPresenceChange R22
FriendPresenceService C67 | ReportConnected,ReportDisconnected
IFriendPresenceService I23 | ReportConnected,ReportDisconnected
## Bastion.Server.Application.Friends.Requests
FriendRequestBoard R26
FriendRequestOutcome E7 | RequestSent,FriendshipStarted
FriendRequestService C245 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,RejectFriendRequest,SearchPlayers,SendFriendRequest
FriendRequestSummary R22
IFriendRequestService I106 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,RejectFriendRequest,SearchPlayers,SendFriendRequest
## Bastion.Server.Application.Friends.Roster
FriendListService C69 | ListFriends,RemoveFriend
FriendRoster R23
FriendStatus R19
FriendSummary R19
IFriendListService I36 | ListFriends,RemoveFriend
IPlayerPresence I6 | IsPlayerConnected
## Bastion.Server.Application.Friends.Search
FriendCodeUnavailableException C23
FriendRelationship E10 | None,RequestSent,RequestReceived,AlreadyFriends,OwnAccount
FriendRelationshipResolver C69 | Load,Resolve
IFriendCodeGenerator I6 | CreateCode
PlayerDirectory C67 | DrawFreeFriendCode,FindByCodeOrNickname,FindByFriendCode
PlayerSearchResult R19
## Bastion.Server.Application.GameModes
IGameModeRepository I13 | ListActiveGameModeIds,ListActiveGameModes,ListGameModes
## Bastion.Server.Application.Mail
AccountNoticeSender C34 | Send
IAccountNoticeSender I8 | Send
IVerificationEmailSender I6 | Send
VerificationEmail C34 | Create
VerificationEmailException C23
VerificationEmailKind E11 | Registration,LogIn,TwoFactorRemoval,TwoFactorRemovedNotice,PasswordChangedNotice,TwoFactorEnabledNotice
## Bastion.Server.Application.Matches
ConfirmedMatchSave C50 | IsStored,Run
IMatchGate I18 | Close,HasPendingClosure,Open,Run
IMatchRepository I59 | FindAccountIdsWithUnfinishedParticipation,FindActiveGameMode,FindEloRating,FindEloRatingsByAccountId,FindGameMode,FindMatch,FindMatchIdsWithAbsentPlayer,FindMatchIdsWithRunOutClock,FindMatchesInProgress,FindMissedMatchId,FindModeStatistics,FindNicknames,FindUnfinishedMatchId,HasUnfinishedParticipation,+9
MatchBoardSize C24 | Find
MatchGate C94 | Close,HasPendingClosure,Open,Run
MatchNotJoinedException C23
MatchRepositoryException C29
## Bastion.Server.Application.Matches.Abandonment
IMatchAbandonmentService I61 | AbandonForSanction,AbandonMatch,PreviewAbandonment
MatchAbandonmentService C155 | AbandonForSanction,AbandonMatch,PreviewAbandonment
## Bastion.Server.Application.Matches.Clock
IMatchClockService I29 | ExpireRunOutClocks,ResolveAbsences
IMatchReviewLog I10 | HasFallenBehind,RecordReview
MatchClockService C189 | ExpireRunOutClocks,ResolveAbsences
MatchReviewLog C31 | HasFallenBehind,RecordReview
## Bastion.Server.Application.Matches.Closure
IMatchCloser I29 | AnnounceDeparture,AnnounceEnd,CloseAfterMove,CloseWithoutMove,CompleteClosure,DescribeDeparture,DescribeEnd,ExpireClock,ExpireOverdueClock,ResolveAbsence,SettleOverdue
IMatchClosureRetryService I17 | RetryDueClosures
IMatchClosureStore I16 | Find,Keep,ListDue,Remove
IMatchEndNotifier I13 | NotifyMatchEnded,NotifyParticipationEnded
MatchCloser C404 | AnnounceDeparture,AnnounceEnd,CloseAfterMove,CloseWithoutMove,CompleteClosure,DescribeDeparture,DescribeEnd,ExpireClock,ExpireOverdueClock,ResolveAbsence,SettleOverdue
MatchClosure R29
MatchClosureKind E7 | AfterMove,WithoutMove
MatchClosurePendingException C25
MatchClosureRetryService C74 | RetryDueClosures
MatchClosureStore C51 | Find,Keep,ListDue,Remove
MatchDecider C57 | FindAccountId
MatchEndNotice R19
MatchEnding R12
ParticipationEndNotice R25
PendingMatchClosure R14
PlayerStanding R20
## Bastion.Server.Application.Matches.Connection
IMatchConnectionNotifier I13 | NotifyOpponentDisconnected,NotifyOpponentReconnected
IMatchConnectionService I91 | FindMissedMatchId,FindOngoingMatch,MarkDisconnected,RecoverMatchesAfterRestart,RejoinMatch,ResumeMatch
MatchConnectionService C283 | FindMissedMatchId,FindOngoingMatch,MarkDisconnected,RecoverMatchesAfterRestart,RejoinMatch,ResumeMatch
MatchSnapshot R25
OpponentDisconnection R5
## Bastion.Server.Application.Matches.Draws
DrawAnswer R3
DrawNotPendingException C23
DrawOfferRejectedException C20
IMatchDrawNotifier I12 | NotifyDrawExpired,NotifyDrawOffered,NotifyDrawRejected
IMatchDrawService I49 | OfferDraw,RespondToDraw
MatchDrawService C141 | OfferDraw,RespondToDraw
## Bastion.Server.Application.Matches.Moves
ChosenPawnMove R21
ChosenWall R14
IMatchMoveNotifier I10 | NotifyPawnMoved,NotifyWallPlaced
IMatchMoveService I64 | MovePawn,PlaceWall
IllegalMoveException C23
IllegalWallException C18
MatchMoveService C299 | MovePawn,PlaceWall
NotYourTurnException C19
PawnMoveNotice R16
WallPlacementNotice R20
## Bastion.Server.Application.Matchmaking
IMatchmakingNotifier I15 | HasNotificationChannel,NotifyMatchFound,NotifyPresenceRequested,NotifySearchEnded
MatchPairing R21
SearchEndReason E7 | PresenceExpired,MatchCreationFailed
## Bastion.Server.Application.Matchmaking.Creation
CreatedMatch R24
CreatedMatchParticipant R22
IRankedMatchCreator I8 | CreateMatch
ITurnOrderShuffler I8 | ShuffleTurnOrder
RankedMatchCreator C247 | CreateMatch
## Bastion.Server.Application.Matchmaking.Pool
IMatchmakingDispatcher I8 | ReviewAndNotify
IMatchmakingPool I30 | Complete,ConfirmPresence,FindSearchStart,IsAwaitingPresence,IsSearching,IsStillPaired,Place,Release,Review,TryRemove,UndoPairing
MatchmakingDispatcher C62 | ReviewAndNotify
MatchmakingPool C267 | Complete,ConfirmPresence,FindSearchStart,IsAwaitingPresence,IsSearching,IsStillPaired,Place,Release,Review,TryRemove,UndoPairing
PoolReview R25
PresenceRequest R5
## Bastion.Server.Application.Matchmaking.Search
IMatchSearchService I46 | CancelSearch,ConfirmPresence,StartSearch
IMatchmakingPlayerVerifier I12 | VerifyPlayerCanKeepSearching,VerifyPlayerCanSearch
MatchSearchService C99 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingPlayerVerifier C83 | VerifyPlayerCanKeepSearching,VerifyPlayerCanSearch
SearchRejectedException C14
SearchRejection E9 | NotificationsUnavailable,UnfinishedMatch,InRoom,InvalidChoice
## Bastion.Server.Application.Moderation
IBannedWordRepository I10 | ListChatTerms,ListNicknameTerms
IModerationLogRepository I8 | Add
IPlayerReportService I20 | ReportPlayer
IReportRepository I18 | Add,HasDuplicate,IsMatchParticipant,ListPending,ListSubmissionTimes
ISanctionNotifier I8 | NotifySanctionApplied
ISanctionRepository I15 | Add,CountReceived,ListAccountSanctions,ListChatSanctions
PlayerReport R16
PlayerReportService C233 | ReportPlayer
ReportRejectedException C19
ReportRejection E10 | InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
## Bastion.Server.Application.PlayedMatches
IPlayedMatchRepository I12 | CountFinished,ListFinishedPage,ListSharedFinished
IPlayedMatchService I25 | ListPlayedMatches
PlayedMatch R32 | FindOwnEndReason
PlayedMatchEntry R19
PlayedMatchFilter R27
PlayedMatchPage R22
PlayedMatchSelection R29
PlayedMatchService C73 | ListPlayedMatches
SharedMatch R25
SharedStandings R20
## Bastion.Server.Application.PrivateChat
ConversationPartner R19
ConversationSummary R22
IMessageRepository I18 | Add,CountUnreadByAuthor,ListConversation,ListLatestPerPartner,MarkRead
IPrivateChatService I76 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
IPrivateMessageNotifier I6 | NotifyPrivateMessage
PrivateChatService C178 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateConversation R28
PrivateMessageDelivery R21
PrivateMessageDraft R19
PrivateMessageEntry R19
## Bastion.Server.Application.Profiles
EditableProfile R21
IProfileEditService I43 | GetEditableProfile,SaveProfile
IProfilePhotoFolder I12 | Delete,Read,Write
IProfilePhotoService I63 | ChangePhoto,GetPhoto,RemovePhoto
IProfileQueryService I31 | GetProfile
ISocialLinkRepository I13 | Add,ListUrlsByAccount,RemoveAll
ModeRecord R20
PlayerProfile R25
ProfileEditService C133 | GetEditableProfile,SaveProfile
ProfileOwner R25
ProfilePhotoFolderException C23
ProfilePhotoService C183 | ChangePhoto,GetPhoto,RemovePhoto
ProfileQueryService C140 | GetProfile
ProfileRejectedException C20
ProfileRejection E12 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
ProfileShowcase R20
SharedMatchSummary R29
SharedRecord R23
## Bastion.Server.Application.Ranking
EloSummary R3
IModeStatisticRepository I17 | Add,CountQualified,CountQualifiedAhead,ListByAccount,ListQualifiedPage
IRankingService I56 | ListRankingPage,SearchRanking
RankingEntry R25
RankingFilter R33 | CreateForFriends,CreateGlobal
RankingPage R24
RankingPaging R28 | Create
RankingRejectedException C14
RankingRejection E7 | MissingQuery,GameModeUnavailable
RankingScope E7 | Global,Friends
RankingSearchTerm R19
RankingSelection R5
RankingService C196 | ListRankingPage,SearchRanking
## Bastion.Server.Application.Registrations
AccountRegistrationService C527 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
IAccountRegistrationService I77 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
NicknameAvailability E9 | Available,Invalid,NotAllowed,InUse
NicknameCheck R19
RegistrationField E11 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
RegistrationForm C20
RegistrationProblem E10 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
RegistrationRejectedException C16
RegistrationRejection R26
VerificationCodeDelivery E7 | Sent,NotSent
VerificationRejectedException C14
VerificationRejection E7 | Invalid,Expired
VerificationResendThrottledException C14
## Bastion.Server.Application.Rooms
IPrivateMatchCreator I9 | CreateMatch
IPrivateRoomService I126 | ChangeSettings,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
IRoomCodeGenerator I6 | CreateCode
IRoomKeeper I47 | ChangeSettings,CloseIdleRooms,CloseRoomsLeftOpen,DeclineInvitation,EndInvitationsTo,ExpireInvitations,FindRoomOf,Invite,Join,JoinInvited,Kick,Leave,LeaveAfterLogout,MarkDisconnected,+5
IRoomNotifier I18 | NotifyIdleRoomClosed,NotifyInvitationEnded,NotifyInvited,NotifyKicked,NotifyRoomClosed,NotifyRoomUpdated
IRoomPlayerVerifier I13 | VerifyPlayerCanBeInvited,VerifyPlayerCanEnterRoom,VerifyRegisteredPlayerCanEnterRoom
IRoomRegistry I58 | Admit,AdmitInvitee,BeginStart,CancelStart,ChangeSettings,CompleteStart,CreateUnusedCode,DeclineInvitation,FindHostedRoom,FindRoomOf,ForgiveFailedCode,HasUsedUpCodeAttempts,Invite,IsInRoom,+10
IRoomRepository I22 | AddRoom,ChangeRoomSettings,CloseOpenRooms,CloseRoom,IsCodeTaken,IsRoomInMatch,SaveRoomMatch
IRoomSettingsValidator I8 | Validate
OpenRoomNotFoundException C23
PrivateMatchCreator C160 | CreateMatch
PrivateRoomService C129 | ChangeSettings,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RequestedRoomSettings R5
RoomCodeUnavailableException C23
RoomDeparture R25
RoomKeeper C461 | ChangeSettings,CloseIdleRooms,CloseRoomsLeftOpen,DeclineInvitation,EndInvitationsTo,ExpireInvitations,FindRoomOf,Invite,Join,JoinInvited,Kick,Leave,LeaveAfterLogout,MarkDisconnected,+5
RoomKick R10
RoomMemberSnapshot R20
RoomPlayerVerifier C107 | VerifyPlayerCanBeInvited,VerifyPlayerCanEnterRoom,VerifyRegisteredPlayerCanEnterRoom
RoomRegistry C582 | Admit,AdmitInvitee,BeginStart,CancelStart,ChangeSettings,CompleteStart,CreateUnusedCode,DeclineInvitation,FindHostedRoom,FindRoomOf,ForgiveFailedCode,HasUsedUpCodeAttempts,Invite,IsInRoom,+10
RoomRejectedException C33
RoomRejection E20 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidSettings,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable
RoomRepositoryException C29
RoomSettingsValidator C39 | Validate
RoomSnapshot R83 | Capture,GetHost,GetInvitation,GetSeatCount,ListAccountIdsExcept
## Bastion.Server.Application.Rooms.Invitations
EndedInvitation R22
FriendInvitationService C132 | AcceptInvitation,DeclineInvitation,InviteFriend
IFriendInvitationService I67 | AcceptInvitation,DeclineInvitation,InviteFriend
InvitationSnapshot R29 | Capture
RequestedInvitation R19
RoomInvitationEndReason E9 | Declined,Expired,Withdrawn,Accepted
RoomInvitationRejectedException C22
RoomInvitationRejection E12 | NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
## Bastion.Server.Application.Security
AuthenticatorKey R23
GeneratedToken C19
HashedPassword C19
IPasswordHasher I10 | HashNewPassword,IsPasswordCorrect,SimulatePasswordCheck
ISessionTokenGenerator I8 | Generate,Hash
ITwoFactorProvider I12 | CreateKey,FindMatchingTimeStep
IVerificationCodeGenerator I8 | Generate,Hash
## Bastion.Server.Application.Sessions
ActiveSessions C25 | CloseAll
ConnectedPlayer R21
GuestAccountException C23
ILogoutService I21 | LogOut
IPlayingDevice I14 | HasChosenAnotherDevice,HasPlayingDevice,IsConnected,IsPlaying,MoveTo
ISessionChannelCloser I10 | CloseAccountChannels,CloseSessionChannels
ISessionExpiryService I16 | CloseExpiredSessions
ISessionRepository I19 | Add,FindByTokenHash,IsOpen,ListExpired,ListOpen
ISessionVerifier I19 | IsSessionOpen,Verify,VerifyIdentity,VerifyRegistered,VerifyRegisteredIdentity,VerifySession
InvalidSessionException C23
LogoutService C78 | LogOut
PlayerSession R16
SessionExpiryService C69 | CloseExpiredSessions
SessionVerifier C128 | IsSessionOpen,Verify,VerifyIdentity,VerifyRegistered,VerifyRegisteredIdentity,VerifySession
## Bastion.Server.Host
PeriodicReviewService C46
Program C137 | Main
SecuritySettings C22
ServerCertificate C54 | ApplyTo,Dispose,Load
ServerSettings C12
ServiceBindings C47 | CreateLargeMessageBinding,CreateNotificationBinding,CreateStandardBinding
ServiceRegistration C239 | AddBastionApplication,AddBastionHost,AddBastionServices
ValidatedSettings C43 | Load
## Bastion.Server.Host.Accounts
AccountService C232 | AbandonLogIn,CompleteLogIn,CompleteLogInWithEmailCode,EnterAsGuest,LogIn,SendLoginEmailCode
AccountSettingsService C134 | ChangePassword,ChangePreferredLanguage,LogOut
AccountSettingsTranslator C81 | RequireChange,RequireLanguageCode,ToFault
LoginTranslator C142 | ToAttempt,ToConnection,ToFault,ToSession
TwoFactorService C233 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteDisablingWithEmailCode,CompleteEnablingTwoFactor,IsTwoFactorEnabled,SendRemovalEmailCode,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorTranslator C199 | CreateMissingVerificationFault,RequireAnswer,RequireEmailAnswer,RequireVerificationToken,ToFault,ToIssuedVerification,ToSetup
## Bastion.Server.Host.Chat
ChatService C93 | OpenLobbyChat,SendChatMessage,SendMatchChatMessage
ChatTranslator C133 | RequireText,ToChatLog,ToFault,ToLobbyChatNotification,ToMatchChatNotification,ToReceipt
## Bastion.Server.Host.Common
CallerAddress C31 | GetCurrent
ContractArray C21 | ConvertAll
FaultExceptionFactory C17 | Create
ServiceFailureHandler C91 | AddBindingParameters,ApplyDispatchBehavior,HandleError,ProvideFault,Validate
## Bastion.Server.Host.Friends
FriendPresenceReporter C63 | ReportDisconnected
FriendshipService C160 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
FriendshipTranslator C198 | ToFault,ToFriendList,ToFriendRequestList,ToFriendRequestResult,ToFriendshipStartedNotification,ToPresenceNotification,ToRelationship,ToRequestNotification,ToSearchEntries
IFriendPresenceReporter I6 | ReportDisconnected
## Bastion.Server.Host.Leaderboards
LeaderboardService C103 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardTranslator C159 | ToFault,ToLeaderboardEntries,ToLeaderboardGameMode,ToLeaderboardPage,ToRankingSearchTerm,ToRankingSelection
## Bastion.Server.Host.MatchHistory
MatchHistoryService C57 | ListMatchHistory
MatchHistoryTranslator C144 | RequireSelection,ToFault,ToMatchHistoryPage
## Bastion.Server.Host.Matches
MatchClockBackgroundService C46
MatchClosureRetryBackgroundService C30
MatchConnectionWatcher C138 | StartAsync,StopAsync
MatchService C230 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw,ResumeMatch
MatchSnapshotTranslator C183 | ToContractSnapshot,ToOngoingMatch
MatchTranslator C308 | CreateUnreadableWallFault,ToChosenPawnMove,ToChosenWall,ToContractEndReason,ToContractOrientation,ToContractPreview,ToContractResult,ToFault,ToMatchEndedNotification,ToParticipationEndedNotification,ToPawnMovedNotification,ToWallPlacedNotification
## Bastion.Server.Host.Matchmaking
MatchmakingBackgroundService C27
MatchmakingService C91 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingTranslator C131 | ToFault,ToMatchFoundNotification,ToPresenceRequestedNotification,ToSearchChoice,ToSearchEndedNotification
## Bastion.Server.Host.PrivateChat
ConversationService C120 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateChatTranslator C87 | ToConversationEntries,ToConversationLog,ToPrivateMessageNotification,ToReceipt
## Bastion.Server.Host.Profiles
ProfileService C153 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
ProfileTranslator C192 | RequireNickname,RequirePhoto,RequireProfile,ToFault,ToProfileCard,ToProfileContent
## Bastion.Server.Host.Registrations
RegistrationService C168 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
RegistrationTranslator C238 | ToAttempt,ToCheckResult,ToContractDelivery,ToFault,ToForm
## Bastion.Server.Host.Reports
ReportService C178 | ReportPlayer
ReportTranslator C100 | RequireReport,ToFault,ToSanctionAppliedNotification
## Bastion.Server.Host.Rooms
RoomAbsenceReviewService C26
RoomCleanupService C89 | StartAsync,StopAsync
RoomIdlenessReviewService C26
RoomInvitationExpiryService C27
RoomInvitationService C125 | AcceptInvitation,DeclineInvitation,InviteFriend
RoomService C174 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RoomTranslator C320 | ToClosedNotification,ToFault,ToInvitationRejectedFault,ToOwnRoomResult,ToRequestedSettings,ToRoomInvitationEndedNotification,ToRoomInvitationNotification,ToRoomRejectedFault,ToState,ToUpdatedNotification
## Bastion.Server.Host.Sessions
DeviceDirectory C135 | Add,Find,FindPlaying,HasChosenOtherThan,ListAll,ListDevicesOf,MovePlayTo,Remove
DeviceRemoval R12
INotificationChannelRegistry I12 | RegisterChannel
IPlayerConnector I9 | Connect
NotificationChannelRegistry C603 | Broadcast,CloseAccountChannels,CloseSessionChannels,CountListeners,HasChosenAnotherDevice,HasNotificationChannel,HasPlayingDevice,IsConnected,IsPlayerConnected,IsPlaying,MoveTo,NotifyDrawExpired,NotifyDrawOffered,NotifyDrawRejected,+22
NotificationSubscription C167 | CloseAfterPending,Enqueue
PlayerConnector C74 | Connect
PlayerDevices C91 | Add,Find,FindPlaying,HasChosenOtherThan,MovePlayTo,Remove
PlayerDisconnectedEventArgs C17
SessionExpiryBackgroundService C55
SessionService C63 | KeepAlive,Subscribe
SessionTranslator C40 | RequireSessionToken,ToFault,ToSessionAttempt
# base de datos
scripts: 01_create_database.sql,02_create_tables.sql,03_insert_test_data.sql,04_insert_leaderboard_demo.sql,05_create_friends.sql,06_insert_chat_test_data.sql,07_create_private_messages.sql,08_add_turn_clock.sql,09_add_two_factor_key.sql,10_allow_repeated_registration_codes.sql,11_remove_pending_close.sql,12_add_profile_icon_and_links.sql,13_add_profile_photo.sql,14_add_guest_numbers.sql,15_report_players.sql,16_remove_out_of_scope.sql,17_track_ended_sanctions.sql,18_remove_unused_close_reasons.sql,19_add_disconnection_end.sql,20_friend_request_delete_rows_affected.sql,21_remove_unused_log_values.sql,22_add_email_codes.sql,23_count_failed_two_factor_codes.sql,24_record_expired_sessions.sql,25_record_outdated_clients.sql,26_record_rejected_password_changes.sql
## tablas
AccessLog | 02_create_tables.sql | AccessLogId,AccountId,EnteredIdentifier,Result,IpAddress,OccurredAt
Account | 02_create_tables.sql | AccountId,AccountType,AccountStatus,Role,Nickname,Email,PasswordHash,PasswordSalt,BirthDate,PreferredLanguage,FailedAttempts,LastFailedAttemptAt,LockedUntil,IsTwoFactorEnabled,RegisteredAt,LastVerificationSentAt,LastRecoverySentAt,TermsVersion,TermsLanguage,TermsAcceptedAt,DeletedAt
Appeal | 02_create_tables.sql | AppealId,SanctionId,Text,HasFlaggedLanguage,SubmittedAt,Status,ModeratorId,AssignedAt,ResolutionNote,ResolvedAt
BannedWord | 02_create_tables.sql | BannedWordId,Term,Language,Scope
Block | 02_create_tables.sql | BlockerId,BlockedId,BlockedAt
DrawOffer | 02_create_tables.sql | DrawOfferId,MatchId,OffererId,MoveNumber,OfferedAt,Status,RespondedAt
FriendRequest | 05_create_friends.sql | RequesterId,RecipientId,RequestedAt,PairLowId,PairHighId
Friendship | 05_create_friends.sql | AccountAId,AccountBId,BefriendedAt
GameMode | 02_create_tables.sql | GameModeId,Code,BoardSize,PlayerCount,WallsPerPlayer,IsActive
Match | 02_create_tables.sql | MatchId,GameModeId,MatchType,Status,ClockMinutes,StartedAt,EndedAt,EndReason,CurrentTurn
Message | 02_create_tables.sql | MessageId,AuthorId,Channel,MatchId,RoomId,Text,SentAt
ModeStatistic | 02_create_tables.sql | AccountId,GameModeId,EloRating,LastMatchAt,MatchesPlayed,MatchesWon,MatchesLost,Abandonments
ModerationLog | 02_create_tables.sql | ModerationLogId,ModeratorId,Action,AffectedAccountId,Detail,OccurredAt
Move | 02_create_tables.sql | MatchId,MoveNumber,AccountId,MoveType,FromSquare,ToSquare,Groove,Orientation,TimeSpent,PlayedAt
Mute | 02_create_tables.sql | AccountId,MutedId,MutedAt
Participation | 02_create_tables.sql | MatchId,AccountId,TurnOrder,PawnSymbol,CurrentSquare,RemainingWalls,RemainingClock,InitialElo,FinalElo,EloChange,Result,Placement,EndReason,IsConnected,DisconnectedAt,IsFinished
Report | 02_create_tables.sql | ReportId,ReporterId,ReportedId,Reason,Description,MatchId,SubmittedAt,Status,ModeratorId,AssignedAt,ResolutionNote,ResolvedAt
Room | 02_create_tables.sql | RoomId,Code,HostId,GameModeId,WallsPerPlayer,ClockMinutes,Status,MatchId,CreatedAt,LastActivityAt
Sanction | 02_create_tables.sql | SanctionId,AccountId,ModeratorId,ReportId,Scope,SanctionType,Reason,StartedAt,EndedAt,RevokedAt,ReplacementSanctionId,IsActive
Session | 02_create_tables.sql | SessionId,AccountId,TokenHash,StartedAt,ExpiresAt,LastUsedAt,EndedAt,CloseReason,IpAddress,DeviceFingerprint,DeviceName,ClientVersion
VerificationCode | 02_create_tables.sql | VerificationCodeId,AccountId,Purpose,CodeHash,TargetEmail,IssuedAt,ExpiresAt,Attempts,Status
## procedimientos
usp_Block_Apply | 02_create_tables.sql
usp_Block_Delete | 02_create_tables.sql
usp_FriendRequest_Delete | 05_create_friends.sql
usp_FriendRequest_Delete | 20_friend_request_delete_rows_affected.sql
usp_Friendship_Delete | 05_create_friends.sql
usp_Mute_Delete | 02_create_tables.sql
usp_Room_Close | 02_create_tables.sql
usp_SocialLink_DeleteByAccount | 12_add_profile_icon_and_links.sql
