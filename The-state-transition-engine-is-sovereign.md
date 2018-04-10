There's always been a state-transition engine in SuiteCRM-Outlook-Plugin, but it wasn't documented and wasn't policed. In branch `3.0.11-develop` I set out to police state transitions rigorously. I strongly believe that this is the right way to go, but currently legacy ad-hoc tests are fighting with the state-transition engine and the result is unreliability. I've copied some of the STE policing into the `3.0.10-develop` branch and that could be the reason for regressions there.

Nevertheless, it seems to me that the state transition engine is a much better way of controlling transmission than the huge amounts of ad-hoc `Should` functions which have been added over time, primarily because the state transition engine was undocumented and unpoliced.

## States

States are currently set on a wrapper class around each kind of Outlook item. Outlook isn't really object oriented, but there's a misleading interface to it which looks a bit object oriented; specifically, the different kinds of Outlook item do not inherit from a common superclass, simply because there is no concept of a class hierarchy.

The wrapper classes are `AppointmentSyncState`, `CallSyncState`, `ContactSyncState`, `MeetingSyncState` and `TaskSyncState`, all deriving from `SyncState<t>` and ultimately from `SyncState`; the name probably derives from the fact that the object was probably originally intended primarily to hold the state transition engine state, but even given that hypothesis the name is a little confusing, and, additionally, the class has accreted lots of other functionality in the mean time. There's no doubt that a wrapper class is useful, particularly in view of the lack of class hierarchy for Outlook items, but the present items are a mess.

Current states are (and I think this set is more or less right):
```C#
        /// <summary>
        /// States a SyncState object can be in with regard to transmission and synchronisation
        /// with CRM. See TxState.
        /// </summary>
        public enum TransmissionState
        {
            /// <summary>
            /// This is a new SyncState object which has not yet been transmitted.
            /// </summary>
            NewFromOutlook,
            /// <summary>
            /// This is a SyncState representing an outlook item which was present when 
            /// Outlook was started.
            /// </summary>
            PresentAtStartup,
            /// <summary>
            /// This is a SyncState object representing a outlook item which has just been 
            /// created from a CRM item.
            /// </summary>
            NewFromCRM,
            /// <summary>
            /// A change has been registered on this SyncState object but it has
            /// not been transmitted.
            /// </summary>
            Pending,
            /// <summary>
            /// This SyncState has been queued for transmission but has not yet been
            /// transmitted.
            /// </summary>
            Queued,
            /// <summary>
            /// The Outlook item associated with this SyncState has been transmitted,
            /// but no confirmation has yet been received that it has been accepted.
            /// </summary>
            Transmitted,
            /// <summary>
            /// The Outlook item associated with this SyncState has been transmitted
            /// and accepted by CRM.
            /// </summary>
            Synced,
            /// <summary>
            /// A state is put into state PendingDeletion if it is not found in CRM at 
            /// one synchronisation run; if it is not found in the subsequent run and is
            /// still in state PendingDeletion, then it should be deleted.
            /// </summary>
            PendingDeletion,
            /// <summary>
            /// The sync state is in an invalid state and should never be synced.
            /// </summary>
            Invalid
        }
```

All objects start in the state `NewFromOutlook`. Current transitions which are allowed (in branch `3.0.11-develop`) are (again, I think this is more or less right:

```C#
        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.PresentAtStartup"/>.
        /// </summary>
        internal void SetPresentAtStartup()
        {
            lock (this.txStateLock)
            {
                switch (this.TxState)
                {
                    case TransmissionState.NewFromOutlook:
                    case TransmissionState.Pending:
                        this.LogAndSetTxState(TransmissionState.PresentAtStartup);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => PresentAtStartup");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.PresentAtStartup"/>.
        /// </summary>
        internal void SetNewFromCRM()
        {
            lock (this.txStateLock)
            {
                switch (this.TxState)
                {
                    case TransmissionState.NewFromOutlook:
                    case TransmissionState.Pending:
                        this.LogAndSetTxState(TransmissionState.NewFromOutlook);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => NewFromCRM");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Pending"/>.
        /// </summary>
        /// <param name="iSwearThatTransmissionHasFailed">Allows override of state transition 
        /// flow ONLY when transmission has failed.</param>
        internal void SetPending(bool iSwearThatTransmissionHasFailed = false)
        {
            lock (this.txStateLock)
            {
                if (iSwearThatTransmissionHasFailed && this.TxState == TransmissionState.Transmitted)
                {
                    this.LogAndSetTxState(TransmissionState.Pending);
                }
                switch (this.TxState)
                {
                    case TransmissionState.NewFromOutlook:
                    case TransmissionState.PresentAtStartup:
                        /* a new item may, and often will, be set to 'Pending'. */
                    case TransmissionState.Pending:
                        /* If 'Pending', may remain 'Pending'. */
                    case TransmissionState.Synced:
                        /* a synced item, if edited in Outlook, should be set to 'Pending'. */
                    case TransmissionState.PendingDeletion:
                        /* a pending deletion item should be treated like a 'Synced' item */
                        this.LogAndSetTxState(TransmissionState.Pending);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => Pending");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Queued"/>.
        /// </summary>
        internal void SetQueued()
        {
            lock (this.txStateLock)
            {
                switch (this.TxState)
                {
                    case TransmissionState.Pending:
                        this.LogAndSetTxState(TransmissionState.Queued);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => Queued");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Transmitted"/>.
        /// </summary>
        internal void SetTransmitted()
        {
            lock (this.txStateLock)
            {
                switch (this.TxState)
                {
                    case TransmissionState.Queued:
                        this.LogAndSetTxState(TransmissionState.Transmitted);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => Transmitted");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Synced"/>, 
        /// and recache its Outlook item.
        /// </summary>
        /// <param name="iSwearReceivedFromCRM">When an item is received from CRM, it is created or updated in 
        /// Outlook and is likely to be queued for retransmission back to CRM before SetSynced() happens. 
        /// Under this situation ONLY, it's allowable to move from any to Synced.</param>
        internal void SetSynced(bool iSwearReceivedFromCRM = false)
        {
            lock (this.txStateLock)
            {
                if (iSwearReceivedFromCRM)
                {
                    this.TxState = TransmissionState.Synced;
                }
                else
                {
                    switch (this.TxState)
                    {
                        case TransmissionState.NewFromCRM:
                            /* if ol item is created from a CRM record, it will be 'NewFromCRM' then 'Synced' */
                        case TransmissionState.PresentAtStartup:
                            /* when the add-in first starts up, new SyncStates will get synced. */
                        case TransmissionState.Synced:
                            /* if ol item is unchanged but CRM record is changed, it will be 'Synced' then 'Synced' */
                        case TransmissionState.Transmitted:
                            /* if a state has been marked as pending deletion and then is found on the next 
                             * synchronisation run, it should be set back to synced */
                        case TransmissionState.PendingDeletion:
                            /* if ol item is transmitted to CRM, it will be 'Transmitted' then 'Synced' */
                            this.LogAndSetTxState(TransmissionState.Synced);
                            this.OModifiedDate = DateTime.UtcNow;
                            break;
                        default:
                            throw new BadStateTransition($"{this.TxState} => Synced");
                    }
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Synced"/> 
        /// and its CRM entry ID to this crmEntryId, and recache its Outlook item.
        /// </summary>
        /// <param name="crmEntryId">The id of the object in CRM.</param>
        internal void SetSynced(string crmEntryId)
        {
            this.SetSynced();
            this.CrmEntryId = crmEntryId;
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.PendingDeletion"/>.
        /// </summary>
        internal void SetPendingDeletion()
        { 
            lock (this.txStateLock)
            {
                switch (this.TxState)
                {
                    case TransmissionState.NewFromOutlook:
                        /* if a CRM outlook is deleted while Outlook is offline,
                         * you'll get this sequence. */
                    case TransmissionState.Synced:
                        this.LogAndSetTxState(TransmissionState.PendingDeletion);
                        break;
                    default:
                        throw new BadStateTransition($"{this.TxState} => PendingDeletion");
                }
            }
        }


        /// <summary>
        /// Set the transmission state of this SyncState object to <see cref="TransmissionState.Invalid"/>.
        /// </summary>
        /// <remarks>
        /// Removes the invalid sync state from the caches, which will hopefully allow
        /// the system to stabilise itself.
        /// </remarks>
        internal void SetInvalid()
        {
            this.TxState = TransmissionState.Invalid;
            SyncStateFactory.Instance.RemoveSyncState(this);
        }
```

This should be the basis of the new state transition engine.