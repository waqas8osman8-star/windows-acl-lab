# Windows ACL Lab

This was Lab 4 from my cybersecurity coursework, creating and managing an
access control list (ACL) on Windows. I worked from an administrator
command prompt using `icacls`, the built-in Windows tool for viewing and
changing NTFS file and folder permissions.

## What I did

I created a folder called `C:\ProjectACL` and worked through its
permissions step by step.

First I reset the folder's permissions back to the defaults inherited from
its parent:

```
icacls C:\ProjectACL /reset /T /C
```

Then I granted my student account different permission levels, one at a
time, to see how each one applies:

```
icacls C:\ProjectACL /grant:r student:(OI)(CI)(F)
icacls C:\ProjectACL /grant:r student:(OI)(CI)(RX)
icacls C:\ProjectACL /grant:r student:(OI)(CI)(M)
```

The `(OI)(CI)` part means the permission inherits down to files and
subfolders inside ProjectACL. F is Full control, RX is Read and Execute,
and M is Modify. The `/grant:r` replaces any existing permission for that
account instead of stacking on top of it.

Finally I viewed the full ACL to verify the end state:

```
icacls C:\ProjectACL
```

That showed my explicit entry for the student account alongside the
inherited ones for SYSTEM, Administrators, Users, and CREATOR OWNER, with
the inheritance flags on each.

## Why ACLs matter

An ACL controls who gets access to what on a system or network. Getting
permissions right strengthens security and limits the damage if an account
gets compromised, because that account can only reach what it was actually
granted. It is least privilege in practice: give people the access their
job needs and nothing more.

## Evidence

Screenshots from my lab document, in the order I took them.

![Lab screenshot 1](evidence/lab-screenshot-1.png)

![Lab screenshot 2](evidence/lab-screenshot-2.png)

![Lab screenshot 3](evidence/lab-screenshot-3.png)

![Lab screenshot 4](evidence/lab-screenshot-4.png)

![Lab screenshot 5](evidence/lab-screenshot-5.png)
